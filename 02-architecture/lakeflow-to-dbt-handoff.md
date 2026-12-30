# Pipeline-to-dbt Handoff

## Why two tools

| | Declarative pipelines | dbt |
|---|---|---|
| Question answered | "Is this row complete, current and well-formed?" | "What does this mean to the business?" |
| Owner | Data engineering | Domain analytics engineers |
| Change rhythm | Source changes | Business rule changes |
| Tests | Expectations, counts, freshness | Relationships, business invariants |

If a single engineering team owned every rule, **one tool would be enough**. The split is justified by ownership, not by technology.

## Silver contract

| Clause | Content |
|---|---|
| Grain | Exactly one row per stated key |
| Keys | Not null, unique, stable across rebuilds |
| History | Validity columns and their meaning |
| Freshness | Expected publication time |
| Completeness | Input = valid + quarantined + duplicates, published as a figure |
| Compatibility | Additive change free; breaking change with a new version and an overlap period |
| Classification | Personal-data tags on columns |

## Coordination

```mermaid
sequenceDiagram
  participant P as Pipeline
  participant G as Contract gate
  participant D as dbt
  participant V as Published view
  P->>G: Update finished, batch identifier
  G->>G: Counts, keys, freshness
  alt contract met
    G->>D: Start with batch identifier
    D->>D: Build beside current version, test
    D->>V: Switch
  else not met
    G-->>P: Alert, Gold unchanged
  end
```

One job controls the sequence. dbt never starts on a clock while the pipeline runs on another, because that would mix two batches.

## Business logic placement

| Rule | Place |
|---|---|
| Date format, currency parsing | Pipeline |
| Duplicate source delivery | Pipeline |
| Claim status definition | dbt |
| Loss ratio | dbt |
| Fraud score | Model output, stored with model version, consumed by dbt |
| Personal-data masking | Unity Catalog policy, not SQL logic |

## Incremental models

Use a watermark from the **source batch identifier**, not from the time at which Gold was written. A timestamp of the target table can skip rows that arrived while the previous run was in progress. Each incremental model has a scheduled full comparison to detect drift.

The dbt identity creates Gold tables but should not control access to them. Ownership is transferred to a platform group after creation, and a daily audit compares actual grants with the contract.
