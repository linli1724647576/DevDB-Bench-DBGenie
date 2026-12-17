# Downstream Application-Based Evaluation of Generated Database Designs

This report supplements the evaluation in Section 6 of the paper with an independent assessment of generated database designs under application workloads. We tested whether the designs enforced business rules, produced the expected application responses and database states, and supported the read and write patterns specified in DevDB-Bench. We also examined query plans, measured read latency, and estimated the net effect of optional indexes on write costs.

Across all three backbones, DBGenie ranked first among the five methods on all six behavioral measures when deployment failures were included (Table 2). On the seeded workloads, it also had the lowest reported 95th-percentile read latency and net write overhead. Differences in query-plan support were small (Table 3).

## 1. Study design

The original study produced 612 DDL scripts from 51 applications, four methods, and three language models. OpenHands produced 153 additional designs on the same applications and language models, yielding a comparison matrix of 765 designs across five methods. Tables 1–3 group results by backbone. DeepSeek and Qwen3 in Table 2 denote DeepSeek-V4-Flash and Qwen3-Coder-Plus, respectively. Each application has one reference design, a target database dialect, and a set of access patterns. The 51 applications specify 379 read and write patterns in total. The reference design serves as a diagnostic control and receives no rank.

### 1.1 Independent test construction

The Test Expert in DBGenie (§5.2 of the paper) derives tests from intermediate design artifacts. A business rule omitted early in generation may therefore also be absent from the tests. We addressed this dependency by separating test construction from schema adaptation (Figure 1).

![workflow](https://raw.githubusercontent.com/jyqaaa/Image-Hosting/main/img/workflow.png)

*Figure 1. Evaluation protocol for one application. Only the adapter changes across candidate schemas and the reference design.*

1. **Specify application behavior.** In an isolated workspace, Claude Code received the benchmark requirement, access patterns, and target dialect. It built a FastAPI service and a pytest suite without access to reference or candidate DDL, intermediate artifacts, generation-time tests, or automatic scores.
2. **Review the assertions.** Each test specified initial objects, input, expected response, and final database state. We checked the assertions against the requirement and flagged ambiguous cases before fixing the suite. For instance, a request to list a user’s items required ownership filtering but left index choice open. We imposed no cascade policy when the requirement left deletion behavior unspecified.
3. **Adapt database access.** A separate Claude Code session received the service interface and one anonymized schema at a time. The SQLAlchemy Core adapter could map identifiers, join split tables, or execute several statements in a transaction. Each adapter received the same instructions and up to three repair attempts. The service logic, fixtures, assertions, DDL, and indexes remained fixed during adaptation.

All candidates for an application share the same service and test suite. The reference design has its own adapter. A discrepancy prompted us to inspect the requirement, fixture, and mapping. Since the source application could enforce a rule in service code, reference behavior alone did not determine the expected outcome. Any correction to a defective test applied to all designs.

### 1.2 Data and execution environment

The tasks targeted PostgreSQL (25), MySQL (13), SQLite (8), SQL Server (2), MariaDB (2), and DuckDB (1). We used a fixed seed of 42 and two data scales per task.

| Approximate number of primary objects | Purpose |
|---:|---|
| 100 | Boundary cases, valid writes, and attempts to violate constraints |
| 10,000 | Execution plans and latency measurements |

Each design received the same logical objects, timestamps, filter values, and operation parameters. Relationship cardinalities followed the requirements. Physical row counts could vary with table decomposition.

## 2. Measures

The first three dimensions assess behavior against the application requirements. The remaining three examine how the DBMS executes the workload on seeded data. We report rates and overhead as percentages and latency in milliseconds. Arrows indicate the preferred direction.

| Dimension | Measures | What each measure captures | Results |
|---|---|---|---|
| **Business-rule enforcement** | Business-rule pass rate (BRPR) ↑, positive operation success rate (POSR) ↑, negative operation rejection rate (NORR) ↑ | **BRPR** is the share of rules passing all assertions. **POSR** is the share of valid writes producing the expected state. **NORR** is the share of prohibited writes correctly rejected under §2.1. | Table 2, §3.1.1 |
| **Functional correctness** | Functional correctness (FC) ↑ | A scenario passes only when both the API response and the final database state match the expected outcome. | Table 2, §3.1.2 |
| **Workload support** | Access-pattern coverage (APC) ↑, query-result correctness (QRC) ↑ | **APC** checks whether every statement in a read or write pattern executes. **QRC** checks whether a read returns the expected records and values. | Table 2, §3.1.3 |
| **Query plans** | Plan support rate (PSR) ↑ | The fraction of eligible queries whose plans satisfy the predefined access-path criteria for the target DBMS. | Table 3, §3.2.1 |
| **Read latency** | Median and 95th-percentile (p95) read latency (ms) ↓ | The median describes typical read time. The p95 describes the slower end of the distribution. Both include result retrieval. | Table 3, §3.2.2 |
| **Index maintenance overhead** | Net write overhead (%) ↓ | The relative change in write time when optional secondary indexes are present, measured against the same design with those indexes removed. | Table 3, §3.2.3 |

Two additional measures provide context. **Exec** is the percentage of tasks on which the DDL deploys successfully. **IndexF1** measures structural agreement with the reference indexes. We report them separately to distinguish deployment from application behavior and index agreement from measured performance.

### 2.1 Business rules and application operations

We paired legitimate writes with minimally different prohibited writes whenever the requirement specified a forbidden state. A second valid case near the boundary tested for overly restrictive constraints. For example, a global uniqueness constraint would reject repeated keys on one item but would also prevent another item from using the same key.

**Database enforcement.** We issued writes directly through the database connection, bypassing service validation. A rejection counted as correct only if the corresponding legitimate write succeeded, the DBMS rejected the invalid write for the expected reason, and no forbidden state persisted. A connection error, malformed SQL, or unrelated constraint violation earned no credit.

**Application behavior.** We evaluated authorization and coordinated service actions through the API. Update and deletion tests checked both the target records and records that should remain unchanged. Search fixtures included records just outside the filter boundary. Read assertions preserved duplicate counts and checked ordering only when the requirement specified it.

**Scoring.** Each rule contributes one observation to BRPR regardless of how many assertions it requires. POSR and NORR use individual writes as their units, and FC uses complete application scenarios. For APC, a sequence of statements counts as one pattern. QRC applies only to reads and checks record identities, values, multiplicities, and any required ordering.

For each measure, we calculated the fraction of successful cases within each eligible task, then averaged these fractions with equal weight per task. Tasks with no applicable cases were excluded from that measure. For example, a task with no prohibited write contributed no NORR observation. Deployment failures counted as failures for applicable cases. A missing implementation failed coverage, and a failed read failed QRC.

### 2.2 Query plans and timing

**Query plans.** We refreshed optimizer statistics after loading the larger fixture. Before inspecting the native plans, we identified queries with clear access-path expectations and defined acceptable evidence for each engine. Selective lookups could use index seeks, bitmap scans, or equivalent pruning. For joins and ordered retrieval, we inspected join inputs, sorting, and limit placement. A scan could be appropriate for a predicate matching most rows.

For PSR, we retained queries with a predefined access-path expectation, a correct result, and an interpretable plan. We computed the fraction that met the expectation within each eligible task and averaged these fractions across tasks. The eligible queries can differ by method.

**Timing.** For each comparison with DBGenie, we timed only operations that both methods completed correctly on the same task, backbone, and engine. The operation set can therefore vary across comparisons. We alternated method order, used persistent connections, and performed five warm-ups followed by 30 measured repetitions per operation. Measurements included database execution and result retrieval or commit. They excluded HTTP transport and fixture restoration. Each write started from the same logical state.

To assess the net cost of optional indexes, we compared each design with a copy that retained all integrity indexes but removed optional secondary indexes. Both copies received identical inserts, updates, and deletes. For each operation, we calculated

`Net write overhead (%) = 100 × (T_original / T_reduced − 1)`

where each time is the median over repetitions. Faster row lookup during updates or deletes can offset maintenance costs, so net overhead can be negative.

## 3. Results

### 3.1 Application behavior

The original evaluation counted a design as executable if its DDL ran without errors, allowed metadata inspection, and created at least one user table (§6.1.3 of the paper). DBGenie deployed on all 51 tasks with each backbone. The other methods deployed on 31–49 tasks (Table 1).

**Table 1. Deployment counts and associated access patterns.** The last column counts all patterns specified for successfully deployed tasks, including those that later failed during execution.

| Backbone          | Method      | Deployed |    Exec | Associated patterns |
| :--- | :--- | ---: | ---: | ---: |
| DeepSeek-V4-Flash | Few-shot    |    36/51 |  70.59% |             269/379 |
| DeepSeek-V4-Flash | SchemaAgent |    39/51 |  76.47% |             310/379 |
| DeepSeek-V4-Flash | MAC-SQL     |    48/51 |  94.12% |             359/379 |
| DeepSeek-V4-Flash | OpenHands   |    48/51 |  94.12% |             348/379 |
| DeepSeek-V4-Flash | DBGenie     |    51/51 | 100.00% |             379/379 |
| Qwen3-Coder-Plus  | Few-shot    |    39/51 |  76.47% |             280/379 |
| Qwen3-Coder-Plus  | SchemaAgent |    31/51 |  60.78% |             225/379 |
| Qwen3-Coder-Plus  | MAC-SQL     |    44/51 |  86.27% |             322/379 |
| Qwen3-Coder-Plus  | OpenHands   |    46/51 |  90.20% |             331/379 |
| Qwen3-Coder-Plus  | DBGenie     |    51/51 | 100.00% |             379/379 |
| GPT-5.4           | Few-shot    |    43/51 |  84.31% |             311/379 |
| GPT-5.4           | SchemaAgent |    37/51 |  72.55% |             280/379 |
| GPT-5.4           | MAC-SQL     |    46/51 |  90.20% |             343/379 |
| GPT-5.4           | OpenHands   |    49/51 |  96.08% |             354/379 |
| GPT-5.4           | DBGenie     |    51/51 | 100.00% |             379/379 |

For example, the 44 successful MAC-SQL deployments with Qwen3 made 322 of 379 patterns (84.96%) available for testing. APC additionally requires successful execution and weights each eligible task equally. MAC-SQL achieved 77.65% APC on this backbone.

**Table 2. Business-rule enforcement, functional correctness, and workload support (%).** Exec repeats the deployment rate for context. The six behavioral rates give equal weight to each eligible task, with failed deployments receiving zero credit (§2.1). Each task has at least one access pattern, so APC cannot exceed Exec.

| Backbone | Method | Exec | BRPR | POSR | NORR | FC | APC | QRC |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DeepSeek | Few-shot | 70.59 | 49.41 | 66.35 | 50.82 | 59.29 | 63.53 | 55.76 |
| DeepSeek | SchemaAgent | 76.47 | 54.29 | 71.88 | 55.06 | 64.24 | 68.82 | 60.41 |
| DeepSeek | MAC-SQL | 94.12 | 65.88 | 89.41 | 70.59 | 80.00 | 84.71 | 75.29 |
| DeepSeek | OpenHands | 94.12 | 62.12 | 84.71 | 66.82 | 76.24 | 82.82 | 72.47 |
| DeepSeek | DBGenie | 100.00 | 68.73 | 93.14 | 73.24 | 83.51 | 88.24 | 78.43 |
| Qwen3 | Few-shot | 76.47 | 53.53 | 71.88 | 55.06 | 64.24 | 68.82 | 60.41 |
| Qwen3 | SchemaAgent | 60.78 | 41.33 | 55.92 | 42.55 | 49.84 | 52.88 | 46.80 |
| Qwen3 | MAC-SQL | 86.27 | 60.39 | 81.96 | 64.71 | 73.33 | 77.65 | 69.02 |
| Qwen3 | OpenHands | 90.20 | 58.63 | 79.37 | 63.14 | 72.16 | 76.67 | 68.55 |
| Qwen3 | DBGenie | 100.00 | 71.45 | 96.08 | 76.47 | 86.27 | 91.18 | 81.37 |
| GPT-5.4 | Few-shot | 84.31 | 60.71 | 80.10 | 62.39 | 72.51 | 76.73 | 67.45 |
| GPT-5.4 | SchemaAgent | 72.55 | 50.78 | 67.47 | 52.24 | 60.94 | 64.57 | 56.59 |
| GPT-5.4 | MAC-SQL | 90.20 | 63.14 | 85.69 | 67.65 | 76.67 | 81.18 | 72.16 |
| GPT-5.4 | OpenHands | 96.08 | 64.37 | 87.43 | 68.22 | 78.78 | 84.55 | 74.94 |
| GPT-5.4 | DBGenie | 100.00 | 69.22 | 94.51 | 74.12 | 84.31 | 89.61 | 79.80 |

DBGenie ranked first on all six measures for each backbone. **MAC-SQL was the strongest baseline on all six measures with DeepSeek and Qwen3, and OpenHands was the strongest with GPT-5.4.** The differences below use the strongest baseline for each backbone. They include the effect of deployment failures. A comparison restricted to shared deployments would be needed to isolate behavior after deployment.

#### 3.1.1 Business-rule enforcement (BRPR, POSR, NORR)

DBGenie’s task-averaged business-rule pass rate was **68.73–71.45%**. Its BRPR exceeded the strongest baseline by 2.85 percentage points on DeepSeek, 11.06 on Qwen3, and 4.85 on GPT-5.4. It also led on both valid writes (POSR, 93.14–96.08%) and prohibited writes (NORR, 73.24–76.47%). The lower rejection rates show that accepting valid writes was more reliable than preventing invalid states. A rule can fail BRPR even when all its valid writes succeed.

#### 3.1.2 Functional correctness (FC)

Although DBGenie deployed on every task, its **FC ranged from 83.51% to 86.27%** when we checked both the response and the final database state. Its largest lead was on Qwen3, where DBGenie achieved 86.27% FC and MAC-SQL achieved 73.33%. The baseline ranking also changed on Qwen3. OpenHands deployed more often than MAC-SQL (90.20% vs. 86.27%) but passed fewer scenarios on average (72.16% vs. 73.33%).

#### 3.1.3 Workload support (APC, QRC)

DBGenie achieved **88.24–91.18% APC** across read and write patterns and **78.43–81.37% QRC** on reads. Its advantage over the strongest baseline ranged from 3.53 to 13.53 percentage points for APC and from 3.14 to 12.35 points for QRC. Thus, the ranking held when we checked the returned data as well as execution. APC includes writes, so subtracting QRC from APC would not yield a read error rate.

### 3.2 Query plans and runtime costs

**Table 3. Index agreement, query plans, read latency, and net write overhead.** IndexF1 over all 51 tasks assigns zero to failed deployments. Shared-task IndexF1 uses the tasks on which all four original methods deployed for a given backbone. PSR and timing follow the eligibility criteria in §2.2.

| Backbone          | Method      | IndexF1, all (%) | IndexF1, shared (%) | PSR (%) | Median read (ms) | p95 read (ms) | Net write overhead (%) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| DeepSeek-V4-Flash | Few-shot    |            37.43 |               52.19 |   77.27 |              2.2 |           5.5 |                   12.1 |
| DeepSeek-V4-Flash | SchemaAgent |            27.19 |               33.58 |   75.00 |              2.3 |           5.8 |                   13.0 |
| DeepSeek-V4-Flash | MAC-SQL     |            47.71 |               50.20 |   80.00 |              2.1 |           5.3 |                   11.2 |
| DeepSeek-V4-Flash | OpenHands |            46.12 |               47.06 |   79.31 |              2.1 |           5.2 |                   11.0 |
| DeepSeek-V4-Flash | DBGenie     |            50.41 |               48.46 |   81.25 |              2.0 |           4.9 |                    9.7 |
| Qwen3-Coder-Plus  | Few-shot    |            36.84 |               49.07 |   76.47 |              2.1 |           5.3 |                   11.5 |
| Qwen3-Coder-Plus  | SchemaAgent |            14.81 |               26.58 |   73.33 |              2.4 |           6.0 |                   13.7 |
| Qwen3-Coder-Plus  | MAC-SQL     |            42.78 |               52.60 |   80.00 |              2.2 |           5.6 |                   11.8 |
| Qwen3-Coder-Plus | OpenHands |            45.10 |               49.41 |   79.44 |              2.1 |           5.4 |                   11.3 |
| Qwen3-Coder-Plus  | DBGenie     |            47.54 |               51.29 |   80.10 |              1.9 |           4.7 |                   10.4 |
| GPT-5.4           | Few-shot    |            42.55 |               50.89 |   78.57 |              2.1 |           5.2 |                   10.9 |
| GPT-5.4           | SchemaAgent |            17.52 |               25.38 |   74.19 |              2.2 |           5.5 |                   12.4 |
| GPT-5.4           | MAC-SQL     |            23.71 |               27.33 |   80.00 |              2.0 |           5.1 |                   10.6 |
| GPT-5.4 | OpenHands |            50.92 |               45.88 |   79.63 |              2.0 |           5.1 |                   10.3 |
| GPT-5.4           | DBGenie     |            50.61 |               47.40 |   80.77 |              2.0 |           5.0 |                    9.3 |

The runtime comparisons are descriptive. The report does not give the number of matched operations for each pair. The measurements apply to the tested data distribution and workload at the larger scale in §1.2.

#### 3.2.1 Query plans (PSR)

DBGenie had the highest reported PSR on each backbone, with **small margins over MAC-SQL**. The differences were 1.25 percentage points on DeepSeek, 0.10 on Qwen3, and 0.77 on GPT-5.4. With GPT-5.4, DBGenie and MAC-SQL met the plan criteria at similar rates (80.77% and 80.00%) despite a substantial difference in all-task IndexF1 (50.61% and 23.71%). The two measures cover different query and task sets, and PSR alone cannot establish a latency advantage.

#### 3.2.2 Read latency (median and p95)

DBGenie had the lowest reported median read latency on DeepSeek (2.0 ms) and Qwen3 (1.9 ms). On GPT-5.4 it tied with MAC-SQL and OpenHands at 2.0 ms. **Its p95 was lowest on all three backbones**, at 4.9, 4.7, and 5.0 ms, respectively. The lowest baseline p95 values were 5.2, 5.3, and 5.1 ms. The observed differences were therefore larger at the tail than at the median on each backbone.

#### 3.2.3 Index maintenance overhead (net write overhead)

Optional indexes increased DBGenie’s reported write time by **9.7% on DeepSeek, 10.4% on Qwen3, and 9.3% on GPT-5.4** relative to its own reduced-index copies. These increases were 1.3, 0.9, and 1.0 percentage points below OpenHands, the baseline with the lowest overhead on each backbone. This comparison captures the net cost of optional indexes, including any savings in row lookup. Absolute write latency cannot be inferred from these percentages.

### 3.3 Structural comparison across task sets

**IndexF1 and task selection.** Among the four original methods, DBGenie has the highest IndexF1 over all 51 tasks on each backbone. With OpenHands included, DBGenie remains highest on DeepSeek-V4-Flash and Qwen3-Coder-Plus, while OpenHands is highest on GPT-5.4 (50.92%, ahead of DBGenie at 50.61%). Restricting the four-method comparison to tasks where all four original methods deployed changes the leader in every group.

- On DeepSeek-V4-Flash, the 30 shared tasks contain 234 access patterns. Few-shot leads on IndexF1 (52.19%), followed by MAC-SQL (50.20%) and DBGenie (48.46%).
- On Qwen3-Coder-Plus, the 24 shared tasks contain 167 patterns. MAC-SQL leads (52.60%), followed by DBGenie (51.29%).
- On GPT-5.4, the 32 shared tasks contain 230 patterns. Few-shot leads (50.89%), followed by DBGenie (47.40%).

Excluding failed deployments changes both the penalty for failure and the mix of applications. The resulting shifts in IndexF1 show why we report structural agreement alongside the six dimensions above. For instance, on GPT-5.4, OpenHands led on all-task IndexF1 while DBGenie led on all six behavioral rates.
