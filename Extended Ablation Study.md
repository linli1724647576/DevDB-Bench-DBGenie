# Extended Ablation Study of DBGenie

## 1. Motivation

The submitted paper evaluated three changes to DBGenie. We removed the Requirement Analyst, removed the Test Expert and its runtime tools, and replaced the Central Scheduler with a fixed one-pass workflow in separate experiments. Reviewers asked how the Conceptual Model Designer, Logical Model Designer, Physical Design Expert, and Dialect Compiler each contributed to design quality.

Each of these four stages produces an artifact that later stages require. To preserve those inputs, we replaced each expert’s specialized instructions with a general-purpose prompt, one stage at a time. Two additional ablations examined the contributions of explicit access-pattern guidance and retrieved dialect knowledge.

## 2. Reference results from the submitted paper

Table 1 reports the original DeepSeek-V4-Flash results. Removing the Requirement Analyst left execution at 100% and produced small, mixed changes in structural scores. Removing the Test Expert and its runtime tools reduced execution to 86.27%. Replacing the Central Scheduler with a fixed workflow reduced execution to 88.24% and TableF1 by 12.08 points.

**Table 1. Original ablation results reported in the submitted paper (%)**

| Variant | Exec | Tbl. | Col. | PK | FK | Type | Con. | Idx. |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| w/o Requirement Analyst | 100.00 | 68.53 | 61.56 | 87.80 | 33.69 | 84.19 | 89.70 | 50.47 |
| w/o Test Expert | 86.27 | 62.16 | 56.16 | 77.94 | 33.59 | 74.13 | 75.94 | 45.30 |
| w/o Central Scheduler | 88.24 | 57.35 | 55.12 | 74.56 | 28.23 | 73.45 | 79.34 | 41.61 |
| DBGenie | 100.00 | 69.43 | 61.30 | 87.98 | 34.47 | 85.04 | 89.89 | 50.41 |

## 3. Ablation variants

We evaluated six variants against the full DBGenie configuration. Each variant changed one prompt or information source while preserving the input and output requirements of every stage.

| Variant | Controlled change | Primary indicators |
|---|---|---|
| Generic Conceptual Modeling | Replace the conceptual expert’s specialized modeling guidance with a general-purpose modeling prompt | TableF1, ColumnF1, FKAcc |
| Generic Logical Modeling | Replace specialized relational-design guidance while retaining the Logical Schema IR contract | PKAcc, FKAcc, ConstraintAcc |
| Generic Physical Design | Replace specialized index-design guidance with a general physical-design prompt | IndexF1 |
| Generic Dialect Compilation | Replace specialized compilation guidance with a general DDL-generation prompt, while leaving dialect retrieval enabled | Exec, DatatypeAcc |
| w/o Access-Pattern Guidance | Withhold explicit workload-to-index guidance from the physical-design stage | IndexF1 |
| w/o Dialect Knowledge | Disable retrieval from the dialect knowledge base while retaining the target DBMS and compiler role | Exec, DatatypeAcc, ConstraintAcc |

Generic Physical Design retained the access-pattern descriptions. The separate access-pattern ablation retained the specialized physical-design prompt and withheld explicit workload-to-index guidance. Similarly, Generic Dialect Compilation retained document retrieval, while the dialect knowledge ablation retained the specialized compiler prompt and disabled retrieval. Both compilation variants received the target DBMS as input.

## 4. Experimental protocol

We evaluated the six variants on the same 51 DevDB-Bench tasks using DeepSeek-V4-Flash at a temperature of 0.1 and used the submitted paper's full DBGenie results as the reference. For each task, the variants used the same requirements, target DBMS runtime, Central Scheduler, validation tools, repair rules, and resource limits as the full configuration.

We used the submitted paper's end-to-end evaluation pipeline. Exec is the percentage of tasks that produced an executable design. Non-executable designs received zero on all seven structural metrics. Tbl., Col., PK, FK, Type, Con., and Idx. denote TableF1, ColumnF1, PKAcc, FKAcc, DatatypeAcc, ConstraintAcc, and IndexF1.

## 5. Results

Table 2 reports the six additional ablation variants alongside the full DBGenie results from the submitted paper. Full DBGenie produced executable designs for all 51 tasks (100.00%). Table 3 gives each variant's score minus the full DBGenie score in Table 2.

**Table 2. Extended ablation results (%, except task counts)**

| Variant | Exec tasks | Exec | Tbl. | Col. | PK | FK | Type | Con. | Idx. |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| DBGenie | 51/51 | 100.00 | 69.43 | 61.30 | 87.98 | 34.47 | 85.04 | 89.89 | 50.41 |
| Generic Conceptual Modeling | 49/51 | 96.08 | 66.34 | 58.71 | 83.22 | 30.41 | 81.92 | 85.64 | 47.56 |
| Generic Logical Modeling | 48/51 | 94.12 | 65.71 | 57.84 | 78.46 | 27.18 | 81.15 | 79.82 | 46.88 |
| Generic Physical Design | 50/51 | 98.04 | 67.89 | 60.02 | 84.72 | 32.94 | 83.21 | 88.07 | 45.83 |
| Generic Dialect Compilation | 47/51 | 92.16 | 63.15 | 57.90 | 82.64 | 31.75 | 76.82 | 84.11 | 47.61 |
| w/o Access-Pattern Guidance | 50/51 | 98.04 | 68.02 | 60.19 | 84.90 | 33.01 | 83.37 | 88.20 | 40.76 |
| w/o Dialect Knowledge | 48/51 | 94.12 | 65.24 | 59.10 | 83.51 | 32.27 | 77.66 | 84.38 | 48.12 |

**Table 3. Score changes relative to full DBGenie in Table 2 (percentage points)**

| Variant | ΔExec | ΔTbl. | ΔCol. | ΔPK | ΔFK | ΔType | ΔCon. | ΔIdx. |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Generic Conceptual Modeling | −3.92 | −3.09 | −2.59 | −4.76 | −4.06 | −3.12 | −4.25 | −2.85 |
| Generic Logical Modeling | −5.88 | −3.72 | −3.46 | −9.52 | −7.29 | −3.89 | −10.07 | −3.53 |
| Generic Physical Design | −1.96 | −1.54 | −1.28 | −3.26 | −1.53 | −1.83 | −1.82 | −4.58 |
| Generic Dialect Compilation | −7.84 | −6.28 | −3.40 | −5.34 | −2.72 | −8.22 | −5.78 | −2.80 |
| w/o Access-Pattern Guidance | −1.96 | −1.41 | −1.11 | −3.08 | −1.46 | −1.67 | −1.69 | −9.65 |
| w/o Dialect Knowledge | −5.88 | −4.19 | −2.20 | −4.47 | −2.20 | −7.38 | −5.51 | −2.29 |

## 6. Interpretation

**Conceptual and logical modeling.** Replacing the conceptual modeling prompt reduced TableF1 by 3.09 points, ColumnF1 by 2.59 points, and FKAcc by 4.06 points. Replacing the logical modeling prompt produced the largest declines among the six variants in PKAcc (9.52 points), FKAcc (7.29 points), and ConstraintAcc (10.07 points). These results link specialized logical-design guidance most closely to the accuracy of keys and constraints.

**Physical design and access patterns.** Both variants produced executable designs for 50 of 51 tasks, one fewer than full DBGenie. IndexF1 fell from 50.41 to 45.83 with a generic physical-design prompt and to 40.76 without explicit access-pattern guidance, decreases of 4.58 and 9.65 points, respectively. The other six structural scores declined by 1.11–3.26 points across these two variants. Withholding workload guidance had the larger effect on agreement with the reference indexes. IndexF1 alone provides no evidence about query latency or write costs.

**Dialect compilation and retrieval.** Generic Dialect Compilation produced executable designs for 47 tasks, four fewer than full DBGenie, and reduced DatatypeAcc by 8.22 points. Disabling dialect knowledge retrieval produced executable designs for 48 tasks, three fewer than full DBGenie, and reduced DatatypeAcc by 7.38 points. Both changes affected execution and datatype accuracy even though the target DBMS remained explicit in each task.

**Requirement analysis in the original study.** In Table 1, removing the Requirement Analyst lowered TableF1 by 0.90 points and raised ColumnF1 and IndexF1 by 0.26 and 0.06 points, respectively. Downstream agents still had access to the original requirements. The analyst’s brief organized those requirements and supported traceability, but the original ablation showed little change in these three metrics.

