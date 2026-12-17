# Supplementary Report on the Human Evaluation

## 1. Evaluator roles and qualifications

Six researchers or developers participated in the evaluation. Each had at least two years of database development experience and prior involvement in schema or index design. Two reviewers independently evaluated every candidate design. If their initial ratings differed, they discussed the item and sought consensus. A third reviewer adjudicated cases that remained unresolved.

## 2. Evaluation scope and review materials

The evaluation covered 765 candidate designs. DBGenie and three baselines produced 612 designs for the 51 DevDB-Bench tasks using DeepSeek-V4-Flash, Qwen3-Coder-Plus, and GPT-5.4, and OpenHands produced 153 designs on the same 51 tasks with the same three backbones. Reviewers received the application requirement, access-pattern descriptions, target DBMS, and one candidate DDL. These materials allowed reviewers to judge each design in its task context.

OpenHands was evaluated on all 51 tasks with each of the three backbones, contributing 153 additional designs and extending the comparison to 765 designs across five methods. Section 7 reports the OpenHands human evaluation scores together with the scores from the submitted paper.

The candidate method and backbone identities were hidden, and candidates were presented in randomized order. Reviewers did not see the generation process, reference DDL, automatic matching scores, or execution results. They rated the design artifacts from the provided task information and DDL. 

## 3. Evaluation workflow

1. Candidate DDLs were assigned anonymized identifiers and presented in randomized order.
2. Reviewers received a common briefing on the five rating statements and the five-point scale. A trial-rating and calibration step aligned their interpretation before full evaluation.
3. Two reviewers independently inspected each candidate's requirement, access patterns, target DBMS, and DDL. Each reviewer assigned an initial integer rating from 1 to 5 to each of the five statements.
4. We measured agreement between the two initial ratings before discussion or adjudication.
5. Reviewers discussed disagreements, and a third reviewer adjudicated unresolved cases. The final consensus score for each statement could take fractional values on the same 1–5 scale.
6. For each method, backbone, and statement, we averaged the final consensus scores across all 51 tasks and rounded the mean to two decimal places.

The study therefore produced 1,530 initial design-level reviews and 7,650 initial item-level Likert ratings. After discussion or adjudication, each of the 765 designs had one consensus score for each of the five statements, for 3,825 consensus item scores in total.

The OpenHands evaluation contributed 153 designs, comprising 306 initial design-level reviews, 1,530 initial item-level ratings, and 765 consensus item scores. All 153 OpenHands designs were reviewed under the same workflow.

## 4. Rating statements and scoring rubric

The evaluation used five statements on a Likert scale. A score of 1 indicates complete disagreement with the statement, and a score of 5 indicates complete agreement. Scores of 2 and 4 represent intermediate judgments between the adjacent anchor descriptions below.

| ID | Dimension | Rating statement |
|---|---|---|
| Q1 | Requirement coverage | The design covers the core business entities and attributes described in the requirement. |
| Q2 | Requirement coverage | The design appropriately represents entity relationships, ownership, states, and lifecycle information. |
| Q3 | Requirement coverage | The design captures key business rules through primary keys, foreign keys, uniqueness, nullability, and check constraints. |
| Q4 | Access-pattern support | The design provides appropriate physical-design support for the major access patterns. |
| Q5 | Structural quality and maintainability | The table and column organization and naming are clear, and the design avoids structural issues such as redundant or multi-valued attributes that increase development and maintenance costs. |

### Q1. Core entities and attributes

- **1 — Complete disagreement.** The design omits or misrepresents several central business entities or attributes, leaving major parts of the stated application unsupported.
- **3 — Mixed agreement.** The main entities and attributes are present, but one or more important concepts or fields are missing, ambiguous, or represented incompletely.
- **5 — Complete agreement.** The design captures the core entities and important attributes required by the application, with no material omission apparent from the provided requirement.

### Q2. Relationships, ownership, states, and lifecycle

- **1 — Complete disagreement.** Major relationships, ownership semantics, states, or lifecycle information are missing or represented in ways that conflict with the requirement.
- **3 — Mixed agreement.** The main relationships are represented, but some ownership, state, cardinality, or lifecycle details remain incomplete or unclear.
- **5 — Complete agreement.** The relationships and ownership semantics are clear, and the relevant states and lifecycle information are represented consistently with the requirement.

### Q3. Business rules and integrity constraints

- **1 — Complete disagreement.** Several explicit, database-relevant business rules are unsupported or contradicted by the keys and constraints in the design.
- **3 — Mixed agreement.** The design enforces some important rules, but at least one material rule that can be represented through the listed database constraints is missing or only partially captured.
- **5 — Complete agreement.** The applicable key business rules are represented appropriately through primary keys, foreign keys, uniqueness, nullability, and check constraints.

### Q4. Access-pattern support

- **1 — Complete disagreement.** The physical design provides little visible support for major access patterns, or its tables, columns, and indexes are poorly aligned with the described operations.
- **3 — Mixed agreement.** The design supports several common patterns, but some important filters, joins, ordering needs, or other operations lack clear physical-design support.
- **5 — Complete agreement.** The tables, columns, and indexes provide clear and appropriate support for the major described access patterns, with no obvious mismatch between the patterns and the physical design.

### Q5. Structural quality and maintainability

- **1 — Complete disagreement.** The organization or naming is difficult to understand and contains evident structural problems, such as problematic redundancy or multi-valued attributes, that would complicate development or maintenance.
- **3 — Mixed agreement.** The structure is generally understandable, but some naming, organization, redundancy, or attribute-design concerns could make future changes harder.
- **5 — Complete agreement.** The table and column organization and naming are clear, and no material structural concern of the types described in the statement is apparent.

Reviewers assigned scores of 2 or 4 when a design fell between the adjacent anchor descriptions. Q4 reflects an expert judgment from the access patterns and DDL shown to reviewers. It does not represent an observed query plan or a measured latency result.

## 5. Independence, disagreement resolution, and agreement

Each candidate received two independent initial reviews. Reviewers completed their initial ratings before discussing disagreements. For each statement, they then resolved differences through discussion. When they could not reach agreement, a third reviewer adjudicated and established the consensus score used in the reported mean.

The reported overall Cohen's kappa was 0.91 across 765 designs.

## 6. Quality assurance and bias mitigation

- **Reviewer qualifications.** All six reviewers had database development experience and prior involvement in schema or index design.
- **Shared rating instructions.** Reviewers received the same five statements, scale endpoints, and common briefing. Trial ratings were used to calibrate interpretation before the full evaluation.
- **Independent double review.** Two reviewers initially assessed every design, reducing dependence on a single reviewer's judgment.
- **Blinding and randomization.** Method and backbone identities were hidden, and candidate order was randomized.
- **Separation from reference-based scoring.** Reviewers did not see reference DDL, automatic matching scores, or execution results, reducing anchoring to a single schema or automated metric.
- **Resolution and reliability checks.** Disagreements were discussed or adjudicated, and initial inter-rater agreement was measured before resolution.

## 7. Human Evaluation Scores

The table reports the human evaluation means for DBGenie, the three baselines, and OpenHands across the three backbones. The values for the original four methods reproduce Figure 6 of the submitted paper, and the OpenHands rows report the results of the completed evaluation. Higher values indicate stronger agreement with the corresponding statement.

| Statement | Method | DeepSeek-V4-Flash | Qwen3-Coder-Plus | GPT-5.4 |
|---|---|---:|---:|---:|
| Q1 | Few-shot | 3.33 | 3.35 | 3.75 |
| Q1 | SchemaAgent | 2.94 | 2.41 | 3.12 |
| Q1 | MAC-SQL | 3.73 | 3.59 | 3.73 |
| Q1 | OpenHands | 3.76 | 3.61 | 3.94 |
| Q1 | DBGenie | 3.88 | 3.59 | 3.92 |
| Q2 | Few-shot | 3.51 | 3.63 | 3.96 |
| Q2 | SchemaAgent | 3.18 | 2.65 | 3.29 |
| Q2 | MAC-SQL | 4.04 | 3.80 | 3.90 |
| Q2 | OpenHands | 4.12 | 3.88 | 4.14 |
| Q2 | DBGenie | 4.24 | 4.00 | 4.25 |
| Q3 | Few-shot | 3.86 | 4.02 | 4.27 |
| Q3 | SchemaAgent | 3.18 | 2.45 | 2.96 |
| Q3 | MAC-SQL | 4.24 | 3.80 | 3.53 |
| Q3 | OpenHands | 4.35 | 4.00 | 4.35 |
| Q3 | DBGenie | 4.57 | 4.41 | 4.57 |
| Q4 | Few-shot | 3.61 | 3.65 | 3.92 |
| Q4 | SchemaAgent | 3.25 | 2.67 | 3.20 |
| Q4 | MAC-SQL | 3.92 | 3.90 | 3.67 |
| Q4 | OpenHands | 4.04 | 3.98 | 4.20 |
| Q4 | DBGenie | 4.20 | 4.18 | 4.30 |
| Q5 | Few-shot | 3.86 | 4.04 | 4.20 |
| Q5 | SchemaAgent | 3.72 | 3.24 | 3.57 |
| Q5 | MAC-SQL | 3.97 | 3.87 | 3.95 |
| Q5 | OpenHands | 4.27 | 4.18 | 4.41 |
| Q5 | DBGenie | 4.58 | 4.45 | 4.57 |

Against the three original baselines in Figure 6, DBGenie led in 14 of the 15 statement-by-backbone comparisons, tying with MAC-SQL on Q1 for Qwen3-Coder-Plus (3.59). Across the three backbones, DBGenie's means for business-rule representation (Q3, 4.41–4.57) exceeded those for entity and attribute coverage (Q1, 3.59–3.92). These ratings reflect reviewers' assessments of the DDL.

With OpenHands included, DBGenie leads in 13 of the 15 statement-by-backbone comparisons. OpenHands leads on entity and attribute coverage (Q1) with Qwen3-Coder-Plus and GPT-5.4 by 0.02 points. DBGenie scores higher on Q2–Q5 with every backbone, with differences of 0.10–0.41 points. This comparison shows that a general-purpose agent is competitive on entity coverage, while DBGenie performs better on relationships, business-rule representation, access-pattern support, and maintainability.

These results compare perceived design quality across five methods, while the agent comparison addresses the effects of matched repair budgets.
