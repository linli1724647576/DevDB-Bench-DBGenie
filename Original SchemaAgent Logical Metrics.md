# Original SchemaAgent Logical-Design Metrics

## Scope and method

We evaluated the logical schemas emitted by the original SchemaAgent workflow before the added physical-design and dialect-compilation stages. The analysis covers all 51 DevDB-Bench tasks with DeepSeek-V4-Flash, Qwen3-Coder-Plus, and GPT-5.4. Each trace contained a nonempty logical model. We normalized its identifiers and types, then applied the paper's reference-based matcher to the table, column, primary-key, foreign-key, and datatype metrics. Physical indexes and DDL executability are outside this logical-only evaluation.

We report ConstraintAcc using the evaluator's SchemaIR convention, which treats a column with no nullability marker as nullable. This assumption is consequential because none of the 14,633 attributes has a structured nullability field. Inline `NOT NULL` appears in 146 DeepSeek attributes, none of the Qwen attributes, and one GPT attribute. The raw ConstraintAcc values should therefore be read as agreement under this default, not as a distinction between an unspecified and an explicitly nullable column. UNIQUE declarations are also represented inconsistently across the raw formats.

All values below are macro averages over all 51 tasks. The original logical outputs do not require DDL compilation for scoring. The extended SchemaAgent's scores reproduce the submitted-paper evaluation, which assigns zero to a task whose compiled DDL did not execute. DBGenie scores use the same all-task denominator.

## Results

**Table 1. Logical-design metrics on DevDB-Bench (%).**

| Backbone | Method | Tbl. | Col. | PK. | FK. | Type. | Con.* |
|---|---|---:|---:|---:|---:|---:|---:|
| DeepSeek | **Original SchemaAgent** | **57.40** | **53.19** | **50.91** | **14.66** | **79.99** | 4.94 |
| DeepSeek | Extended SchemaAgent | 44.81 | 39.58 | 37.46 | 12.18 | 61.28 | 63.16 |
| DeepSeek | DBGenie | 69.43 | 61.30 | 87.98 | 34.47 | 85.04 | 89.89 |
| Qwen3 | **Original SchemaAgent** | **50.22** | **40.75** | **27.06** | **3.57** | **70.13** | 0.00 |
| Qwen3 | Extended SchemaAgent | 30.79 | 26.23 | 16.20 | 2.21 | 41.21 | 46.29 |
| Qwen3 | DBGenie | 61.80 | 57.52 | 86.18 | 27.41 | 82.80 | 86.53 |
| GPT-5.4 | **Original SchemaAgent** | **60.41** | **51.87** | **27.60** | **13.11** | **84.28** | 0.00 |
| GPT-5.4 | Extended SchemaAgent | 44.75 | 37.25 | 22.51 | 10.31 | 61.88 | 62.60 |
| GPT-5.4 | DBGenie | 65.06 | 60.94 | 85.23 | 37.12 | 84.83 | 88.35 |

## Interpretation

On the 51-task denominator, the original logical outputs score higher than the extended SchemaAgent's reported all-task results on TableF1, ColumnF1, PKAcc, FKAcc, and DatatypeAcc for each backbone. ConstraintAcc is lower because the original logical artifacts specify few explicit nullability and uniqueness constraints under the evaluator's representation. This low score primarily indicates that constraint information was not structurally expressed in the raw logical artifacts; it should not be interpreted as evidence that SchemaAgent actively generated incorrect constraints. The extended all-task scores also include zeros for failed DDL compilation, so the gap reflects the added end-to-end generation path as well as logical-schema quality.

DBGenie remains higher than the original SchemaAgent on all six metrics for all three backbones, with the clearest separation in primary- and foreign-key accuracy. FKAcc remains comparatively low for the original workflow, consistent with its difficulty capturing application-specific relationships. These results isolate the original logical output from extension-stage failures while preserving the paper's distinction between logical design and end-to-end DDL generation.
