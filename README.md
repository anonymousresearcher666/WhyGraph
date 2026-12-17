# WhyGraph

WhyGraph is a Neo4j plugin that repairs Cypher queries whose answer is empty, too small or
too large, and explains why an expected node is missing. It searches over edits of the query
guided by a schema snapshot (labels, relationship types, property statistics) and returns a
rewrite that meets the requested cardinality. Every returned rewrite is checked once on the
data.

All code is in `WhyGraph_code_20261217.zip`. Unzip it and follow this README from the
unzipped folder:

```bash
unzip WhyGraph_code_20261217.zip && cd WhyGraph_code_20261217
```

```
plugin/        Neo4j plugin (Java, Maven)
experiments/   evaluators, workload generators, workloads and profiles, run script,
               why-not comparison with Song, Vasilyeva, Song's why-not, ANNA and Shiny
```

## 1. Requirements

- JDK 17 or later, Maven 3.9
- Neo4j Community 5.x or 2026.x
- Python 3.10+ with `pip install neo4j pyyaml`

## 2. Build and install the plugin

```bash
cd plugin
./scripts/build.sh                                  # builds target/whygraph-plugin-1.0.0.jar
./scripts/install.sh /path/to/dbms                  # copies the jar into a Neo4j Desktop DBMS; or copy target/*.jar into <neo4j-home>/plugins
mvn test                                            # unit and integration tests
```

Restart Neo4j and check that the procedures are loaded:

```cypher
SHOW PROCEDURES YIELD name WHERE name STARTS WITH 'why.' RETURN name ORDER BY name;
```

Build the schema snapshot once per database (and again after the graph changes):

```cypher
CALL why.rebuild_schema_snapshot({allow_snapshot_build: true});
```

`plugin/user_guide.md` documents every procedure and option.

## 3. Using it

```cypher
CALL why.empty("MATCH (p:Person)-[:LIKES]->(t:Tag) RETURN p, t", {});
CALL why.so_few("MATCH (p:Person)-[:KNOWS]->(f:Person) WHERE p.id = 42 RETURN f", 10, {});
CALL why.so_many("MATCH (p:Person)-[:KNOWS]->(f:Person) RETURN p, f", 1000, {});
CALL why.not("MATCH (p:Person)-[:WORKS_AT]->(c:Company) RETURN p, c",
             {p: {labels: ["Person"], properties: {name: "Alice"}}}, {});
```

By default WhyGraph uses only metadata during the search (schema snapshot, statistics and
the planner's `EXPLAIN`). Options in the last argument change this; the main ones:

| Option | Effect |
|---|---|
| `allow_data_queries: true`, `strict_estimate_only: false` | count candidates on the data during the search (WhyGraph-exec mode) |
| `strict_theorem_mode: true` | search for a provably minimal repair |
| `why_many_witness_row: true` | for too-many questions, read one row of the original query to pick key constants |
| `allow_planner_calls: false` | do not call `EXPLAIN` |
| `recheck_predicates_after_repair: true` | drop predicates on properties that a repaired label does not have |
| `structural_prefer_support: true` | rank direction flips, retypes and relabels by their support in the data |
| `certificate_coverage_check` (default `true`) | issue a cardinality certificate only if the snapshot covers every edge of the relationship types used |
| `cost_alpha`, `cost_beta`, `cost_gamma`, `cost_planner_weight`, `cost_stat_weight`, `cost_mode_penalty_scale` | multipliers of the cost terms (default 1.0) |

The profiles in `experiments/profiles/` are the option sets used in the experiments;
`whygraph.yaml` is the default configuration.

## 4. Datasets

- **YAGO 4**: one CSV per node type and per predicate, bulk-loaded with `neo4j-admin database import`.
- **LDBC SNB** SF1 and SF10, generated with the LDBC SNB Datagen and loaded with `neo4j-admin database import`.

Each dataset runs in its own Neo4j instance with the plugin installed and the snapshot built.

## 5. Running the experiments

```bash
export NEO4J_PASSWORD=...                 # never stored by the scripts
export YAGO_URI=bolt://localhost:7687 SF1_URI=bolt://localhost:7688 SF10_URI=bolt://localhost:7689
export YAGO_HOME=... SF1_HOME=... SF10_HOME=...   # Neo4j homes; only for perturbed_schema and load
bash experiments/run_experiments.sh all   # or one experiment name, e.g. paired
```

Results are written to `results/<experiment>/` as JSON lines, one record per request and
configuration, with the returned rewrite, its validated cardinality, latency and search
counters. Every call clears Neo4j's plan cache first and the order of the configurations
rotates from one request to the next, so no configuration benefits from plans compiled by
another. Runs can be resumed: completed (request, configuration) pairs are skipped.

| Experiment | Dataset | Workloads | Profiles |
|---|---|---|---|
| `paired` | YAGO | `yago`, `protocol`, `adversarial` | `paired_all_methods` (WhyGraph, WhyGraph-exec, metadata-only, strict, Song, Song-data, Vasilyeva) |
| `temporal` | YAGO | `temporal` (Wikidata log queries) | `temporal_all_methods` |
| `transfer` | SF1, SF10 | `transfer_sf1`, `transfer_sf10` | `whygraph_structural`, `song_structural_ops_transfer` |
| `whymany` | SF1, SF10 | `whymany_ldbc` | `certification` |
| `stress` | SF10 | `stress_sf10` | `whygraph_and_exec` |
| `multihop` | SF1, SF10 | `multihop_sf1`, `multihop_sf10` | `whygraph_and_exec` |
| `two_fault` | SF1 | `two_fault_sf1` | `two_fault_all_methods`, `whygraph_structural` |
| `whynot` | YAGO, SF1 | `whynot_*`, `whynot_twohop_*` | `whynot` |
| `whynot_compare` | YAGO, SF1 | `whynot_*`, `whynot_twohop_*` | `whynot_baselines` (WhyGraph, Song, Song-data, Vasilyeva) and the Cypher re-implementations of Song et al.'s why-not, ANNA and Shiny (see below) |
| `factorial` | YAGO | `factorial_*` | `factorial` (operator set x evidence) |
| `matched` | YAGO | `matched_deletion_*`, `matched_song_*` | `matched_deletion`, `matched_song_baselines`, `matched_song_whygraph` |
| `structural_ops` | YAGO | `yago`, `protocol`, `adversarial` | `song_structural_ops_paired` |
| `cost_sweep` | YAGO | `yago`, `protocol`, `adversarial` | `cost_sweep` (each coefficient x0.5 and x2) |
| `ablation` | YAGO, SF10 | `protocol_k6plus`, `stress_sf10` | `ablation` (3 repetitions) |
| `certification` | YAGO | `yago`, `protocol`, `adversarial`, `coverage_yago` | `certification` |
| `perturbed_schema` | SF1, YAGO | `transfer_sf1`, `whymany_ldbc`, `protocol` | `perturbed_schema` (needs `SF1_HOME`, `YAGO_HOME`; the original snapshot is restored at the end) |
| `load` | SF10 | `stress_sf10` in the background at 8, 16, 32 repairs/s | `whygraph_and_exec` |

The why-not workloads come with a manifest (hashes of the file and of every case);
`evaluator_whynot.py` refuses to run if they do not match.

### Why-not: comparison with the baselines

`whynot_compare` runs every method on the same why-not cases (40 YAGO + 40 SF1 single-hop,
30 + 30 two-hop), with the same 30-second budget and the same exact oracle
(`why_not_exact.validate_rewrite`): a rewrite counts only if its answer contains the expected
node, identified by its `elementId`, and has 1 to 100 rows. Neo4j's plan cache is cleared
before every call and the order of the methods rotates from one case to the next. Every
record also says whether the rewrite returns exactly the query before the fault and whether
it keeps the pattern connected (no Cartesian product).

- **Song, Song-data, Vasilyeva** (`whynot_compare_baselines.py`, profiles
  `whynot_baselines.yaml`). These are our re-implementations of the cardinality questions of
  Song et al. (why-empty, why-few, why-many) and of Vasilyeva et al. (why-empty, why-so-many);
  they take no missing node. The faulty query is empty in 138 of the 140 cases (checked on the
  graph before the run), so each is called in its why-empty mode with target [1, 100]; the
  two cases whose faulty query is not empty are recorded as not applicable for them
  (`--allow-nonempty`). WhyGraph runs on every case through `why.not`.
- **Song et al.'s why-not** (Song, Namaki and Wu, ICDE 2019), re-implemented for Cypher in
  `song_whynot.py` (runner `whynot_compare_sparql.py`, methods `song-whynot19` and
  `song-whynot19-m99`). It receives the missing node and only relaxes the query: RxL turns a
  literal `u.A = c` into `u.A <= a` or `u.A >= a`, with `a` taken from the nodes with `u`'s
  label near the missing node; RmL removes a literal; RmE removes an edge; no operator changes
  a node label, an edge label or a direction. Operator costs follow the paper (output
  centrality `oc(u, u_o) = d_Q / (d(u, u_o) + 1)`, budget `B = 4`; relaxation weight 1, the
  cheapest), and a rewrite keeps the connected component of the output node. ExactWhyNot
  checks the bounded operator sets on the data in ascending cost and returns the first that
  contains the missing node and satisfies the guard `|Q'(G) \ (Q(G) u V_C)| <= m`:
  `song-whynot19` uses the paper's default `m = 2`, `song-whynot19-m99` uses `m = 99`, which
  matches the 100-row target. Checking every bounded set, not only the maximal ones, is
  generous to the method.
- **ANNA** (Wang et al., Knowledge and Information Systems, 2019) and **Shiny** (Parkin et
  al., WISE 2022), two why-not methods for SPARQL, re-implemented for Cypher in
  `sparql_whynot_methods.py` (runner `whynot_compare_sparql.py`). They do not use the
  plugin. A Cypher pattern maps onto triple patterns one to one: a label `(v:L)` is
  `?v rdf:type L`, a predicate `v.p = c` is `?v p c`, a relationship `(a)-[:T]->(b)` is
  `?a T ?b`. Both substitute the missing node into the query (`elementId(v) = ...`), which
  turns why-not into why-empty, and execute their subqueries on the data; the number of
  executed queries is recorded.
  - *Shiny*: minimal failure-inducing and maximal succeeding subqueries (MFIS/XSS) of the
    substituted query, computed with the lattice-based algorithm (a first MFIS by removing
    atoms one by one, then the largest subqueries that avoid every found MFIS). The rewrite
    is the largest XSS without the substitution (`shiny-parkin22`); `shiny-parkin22-best`
    takes, among all XSS, one that the oracle accepts, an optimistic upper bound since the
    method gives no rule to choose among them.
  - *ANNA*: the query is split into parts (one per subject variable); inside each part the
    patterns are added one at a time to a detecting query in ANNA's selectivity order and
    executed; a pattern that makes the answer empty is modified by Reverse() (direction),
    then Modify() to a related term, then to a variable; patterns that cannot be repaired
    are left to the inter-part step. The graph schema (labels and relationship types that
    the count store connects, by frequency) replaces the ontology that ANNA uses to find
    related terms; a term absent from the schema is replaced by a variable. Reverse() comes
    first because a reversed predicate has similarity 1 with itself, the maximum of ANNA's
    term similarity.

The re-implementations can be checked without Neo4j: `python3 experiments/test_sparql_whynot_methods.py`
and `python3 experiments/test_song_whynot.py` parse every why-not case, check that every
generated query is accepted by the oracle, and run the methods on a synthetic graph built
from each case.

### Generating new workloads

```bash
python3 experiments/gen_workloads.py two-fault   --uri $SF1_URI  --snapshot <neo4j-home>/plugins/why_schema_cache.neo4j.json --out two_fault.yaml
python3 experiments/gen_workloads.py multihop    --uri $SF1_URI  --snapshot <...>.json --out multihop.yaml --k 2,3,4,5,6 --per-k 16
python3 experiments/gen_workloads.py whynot-hard --uri $YAGO_URI --snapshot <...>.json --out whynot_twohop.yaml
python3 experiments/perturb_schema.py audit   --uri $SF1_URI --snapshot <...>.json --out audit.json
python3 experiments/perturb_schema.py perturb --snapshot <...>.json --out perturbed.json --remove-pct 10 --seed 1
```

Each generator writes the workload and a manifest; generated queries are checked on the
data so that every request is a real anomaly.

## 6. License

MIT; see `LICENSE`.
