# DBGenie vs. OpenHands on DevDB-Bench

## 1. Experimental setup

We compared DBGenie with OpenHands, a general-purpose coding agent, on 51 tasks using DeepSeek-V4-Flash, Qwen3-Coder-Plus, and GPT-5.4. Both systems received the same requirements, access patterns, and target DBMS. Both could execute DDL, test queries, inspect plans, and revise designs.

OpenHands selected its own checks through the terminal. DBGenie also used a 3NF validator and retrieved dialect guidance. The limits were 20 native iterations for OpenHands and 20 scheduling rounds for DBGenie, allowing different numbers of repairs.

## 2. Results

**DBGenie led in 19 of 24 comparisons** across eight metrics and three backbones. It produced executable DDL in 153 of 153 runs, compared with 143 for OpenHands. It also scored higher on primary keys, data types, and constraints across all three backbones. OpenHands narrowly led on TableF1 and IndexF1 with GPT-5.4.

**Table 1. Mean scores across 51 tasks (%).** Missing or non-executable DDL received zero on all structural metrics.

![Agent Comparison Report_table1](https://raw.githubusercontent.com/jyqaaa/Image-Hosting/main/img/Agent%20Comparison%20Report_table1.png)

**Table 2. Resource use per task.** Across backbones, DBGenie used more model calls (18.87 vs. 12.74) and tokens but recorded shorter mean runtime (351 vs. 765 seconds).

![Agent Comparison Report_table3](https://raw.githubusercontent.com/jyqaaa/Image-Hosting/main/img/Agent%20Comparison%20Report_table3.png)

## 3. Analysis

**What execution feedback can miss.** With GPT-5.4, OpenHands narrowly led on TableF1 and IndexF1, yet DBGenie scored higher on primary keys and constraints. In our setup, the same OpenHands agent designed the schema and chose which properties to test. If it overlooked a uniqueness rule during design, it could also omit the duplicate-insertion test that would expose the error. The DDL could still execute successfully.

**How specialization helps.** DBGenie records keys and constraints in a shared logical schema. This gives the Dialect Compiler and Test Expert an explicit specification to implement and check. It also helps distinguish a missing rule in the logical design from a rule lost during DDL generation. In the *Extended Ablation Study* on DeepSeek, replacing only the logical designer’s instructions with a generic prompt reduced primary-key accuracy by 9.52 percentage points and constraint accuracy by 10.07 points.

**How the meta-controller guides repair.** The Central Scheduler traces validation failures to the responsible expert and limits repairs to affected artifacts. In Spoolman, the 3NF validator flagged a redundant `remaining_weight` column. The Logical Model Designer removed it and its associated constraint without changing other tables. The scheduler required a successful 3NF recheck before proceeding to physical design. With the same six experts restricted to one fixed pass, executability on DeepSeek fell from 100% to 88.24% and TableF1 from 69.43% to 57.35% (Table 2 of the paper).
