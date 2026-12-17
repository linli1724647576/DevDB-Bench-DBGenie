# Qualitative Analysis of Design Divergence

## Coding protocol

To comprehensively understand the divergences between generated designs and reference designs, we conduct a fine-grained analysis of database schemas produced by DBGenie with three backbone models. Following open-coding principles, we systematically categorize all identified deviations to uncover recurring divergence patterns and their root causes. Each backbone model is evaluated across 51 tasks, yielding a total of 153 samples.

All divergence annotations are performed by three domain experts specializing in database systems and software engineering. For each sample, two experts independently examine the corresponding candidate design, reference design, reconstructed requirements, and workload specifications to record all applicable divergence types. In case of disagreement, the third expert acts as an adjudicator to determine the final label. Before adjudication, we measure the agreement between the two primary annotators using Cohen’s kappa, with an overall inter-annotator agreement of $\kappa=0.92$. A single sample may be assigned to multiple categories when one modeling decision leads to multiple consequences.

We classify the identified database-design divergences into five primary categories. Equivalent or Alternative Design covers differences that still satisfy the same requirements. Missing Requirement and Over-Design refer to cases where the candidate omits or adds business logic relative to the given task. Alignment Error indicates an issue in structural matching rather than a flaw in the database design itself. Underspecified Requirement denotes implementation details present in the reference that cannot be inferred from the reconstructed input.

## Category distribution

| Divergence type | Definition used for coding | DeepSeek (51) | Qwen3 (51) | GPT-5.4 (51) | Total | Share of 153 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Equivalent or Alternative Design | Different entities, relationships, constraints, keys, table decompositions, or indexes preserve the required meaning and behavior. |            38 |         39 |           43 |   120 |        78.4% |
| Missing Requirement | A relationship, uniqueness rule, attribute, or workload support explicitly required by the input is absent or unenforced. | 31 | 34 | 30 | 95 | 62.1% |
| Over-Design | The candidate introduces entities, attributes, constraints, or indexes without support in the requirement or workload and with a plausible maintenance or integration cost. | 28 | 31 | 34 | 93 | 60.8% |
| Alignment Error | The candidate and reference express the same concept, but identifier naming or decomposition prevents the automatic matcher from pairing them. | 24 | 28 | 27 | 79 | 51.6% |
| Underspecified Requirement | The reference contains implementation detail that is not recoverable from the reconstructed requirement or workload. | 12 | 14 | 11 | 37 | 24.2% |

Counts overlap by design. The table is intended to show how often each kind of explanation was needed, rather than to partition the 153 outputs. The acceptable-difference category occurs in 120 coded instances, while likely substantive omissions or additions occur in 188 coded instances.These totals are not percentages of unique designs because a pair can appear in both groups.

## Minimized examples

### 1. Equivalent or Alternative Design

In `Donkie/Spoolman`, the requirement says that a parent cannot have the same metadata key twice. The reference enforces this separately for each parent type. DeepSeek instead uses one polymorphic table with the parent type in the key. Both encode per-parent uniqueness, although the representation differs.

```sql
-- Reference pattern
CREATE TABLE vendor_field (
    vendor_id INTEGER NOT NULL,
    key VARCHAR(255) NOT NULL,
    value TEXT NOT NULL,
    PRIMARY KEY (vendor_id, key)
);

-- DeepSeek candidate
CREATE TABLE custom_attribute (
    parent_type TEXT NOT NULL,
    parent_id INTEGER NOT NULL,
    key TEXT NOT NULL,
    value TEXT NOT NULL,
    PRIMARY KEY (parent_type, parent_id, key)
);
```

The same design choice can preserve uniqueness and still omit parent integrity. That consequence is recorded separately below.

### 2. Missing Requirement

The Spoolman requirement also says metadata must preserve its relationship to each manufacturer, filament, or spool. The reference adds a foreign key for each typed metadata table. The polymorphic candidate has no corresponding constraint, so a metadata row can refer to a nonexistent parent.

```sql
-- Reference
ALTER TABLE vendor_field
    ADD CONSTRAINT fk_vendor_field_vendor_id_1
    FOREIGN KEY (vendor_id) REFERENCES vendor(id);

-- DeepSeek candidate: parent_id has no foreign key
CREATE TABLE custom_attribute (
    parent_type TEXT NOT NULL,
    parent_id INTEGER NOT NULL,
    key TEXT NOT NULL,
    value TEXT NOT NULL,
    PRIMARY KEY (parent_type, parent_id, key)
);
```

For example, the candidate accepts `('spool', 999, 'color', 'red')` even if spool `999` does not exist. This is a concrete integrity gap, separate from the uniqueness rule that the design preserves.

### 3. Over-Design

The wardrobe task explicitly says that users, clothing items, and outfits live outside this schema subset and should be referenced by external identifiers. DeepSeek creates local parent tables and then points the wash-history rows at the local clothing-item stub.

```sql
CREATE TABLE clothing_items (
    external_id TEXT NOT NULL PRIMARY KEY
);

CREATE TABLE wash_care_events (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    clothing_item_external_id TEXT NOT NULL,
    wash_date DATE NOT NULL,
    FOREIGN KEY (clothing_item_external_id)
        REFERENCES clothing_items(external_id)
);
```

The extra stub lets the generated database enforce a local foreign key, but it duplicates identity already owned by the surrounding application and requires synchronization across that boundary.

### 4. Alignment Error

In `Tbeninnovation/Baiss`, the requirement describes response alternatives and search-path scores. The reference and DeepSeek candidate connect scores to the selected-response concept through differently named tables and columns.

```sql
-- Reference
SearchPathScores.ResponseChoiceId -> ResponseChoices.Id

-- DeepSeek candidate
search_path_scores.response_alternative_id -> response_alternatives.id
```

The evaluator reports the reference relationship as missing and the candidate relationship as extra because `ResponseChoices` and `response_alternatives` do not align.

```text
missing: ResponseChoices.MessageId -> Messages.Id
extra:   response_alternatives.message_id -> messages.id
reason:  unmatched table
```

The task's FKAcc is 33.3% for DeepSeek. In context, both tuples link a response object to a message, while the score-to-response link also uses different table and column names. This is an alignment-sensitive mismatch, not evidence by itself that the candidate has no response-to-score relationship.

### 5. Underspecified Requirement

In `davidfowl/TodoApp`, the requirement asks for security tokens but does not specify the ASP.NET Identity token key or provider model. The reference uses a composite key over user, provider, and token name. DeepSeek uses a surrogate token ID and a generic value and expiration instead.

```sql
-- Reference
PRIMARY KEY (UserId, LoginProvider, Name)

-- DeepSeek candidate
id INTEGER PRIMARY KEY,
user_id INTEGER NOT NULL,
token_value TEXT NOT NULL,
expiration TEXT NOT NULL
```

The input does not establish whether provider-scoped, named tokens are required. We therefore cannot classify the different key and fields as a definite omission from the reconstructed requirement alone.

## Implications

The analysis shows that reference agreement is useful for reproducibility but cannot by itself establish semantic correctness, workload support, or maintainability. The downstream application evaluation supplies behavioral evidence, while this analysis explains which observed structural differences are likely acceptable alternatives, input ambiguities, matcher artifacts, or substantive design issues
