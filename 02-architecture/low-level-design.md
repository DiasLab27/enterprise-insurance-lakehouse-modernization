# Low-Level Design

Conceptual content only.

## Catalog layout

| Catalog | Schemas |
|---|---|
| `ins_<env>_ingest` | `landing_meta`, `bronze`, `quarantine` |
| `ins_<env>_core` | `silver_policy`, `silver_claim`, `silver_party` |
| `ins_<env>_<domain>` | `gold`, `share` |
| `ins_<env>_migration` | `legacy_snapshot`, `reconciliation`, `signoff` (temporary) |

## Nested policies and claims

A policy contains insured persons, vehicles or properties, coverages and premiums. A claim contains movements: reserve, payment, recovery.

```mermaid
erDiagram
  POLICY ||--|{ POLICY_VERSION : has
  POLICY_VERSION ||--|{ COVERAGE : contains
  POLICY_VERSION ||--|{ INSURED_OBJECT : covers
  INSURED_OBJECT |o--o{ COVERAGE : "may carry"
  COVERAGE ||--o{ PREMIUM_TRANSACTION : bills
  POLICY_VERSION ||--o{ CLAIM : "in force at occurrence date"
  CLAIM ||--|{ CLAIM_MOVEMENT : records
  COVERAGE ||--o{ CLAIM_MOVEMENT : "is charged to"
  PARTY ||--o{ POLICY_PARTY : plays
  POLICY ||--|{ POLICY_PARTY : involves
```

| Rule | Reason |
|---|---|
| One table per repeating group, with parent key and position | Flattening two arrays into one table multiplies rows and amounts |
| Amounts stay at their native grain | Written premium is a transaction on a coverage; a payment is a movement on a claim and a coverage |
| Coverage may point to an insured object, or to none | In motor insurance, liability may be priced per vehicle, while legal assistance covers the whole policy. **The source grain decides** |
| Line of business and currency on coverage and on every amount | Regulatory and reserving views need them |
| A claim points to the policy version valid at the occurrence date | A later amendment must not change the cover that applied |
| Original structure kept in Bronze | Later needs can be served |
| Reconcile sums after unnesting | Detects a fan-out immediately |
| Movement type and sign preserved | A recovery can be negative and valid |

## Time

Two dates are kept: when a fact is true in the business (`effective_from`) and when the platform learned it (`recorded_at`). A regulatory report can then be reproduced "as known on" its closing date. This bitemporal model costs more, so it applies to policies, claims and reference data only.

Both axes are stored as intervals (`effective_from`, `effective_to`, `recorded_from`, `recorded_to`). Standard change-capture helpers manage one axis, so this needs a custom merge and its own tests.

**Limit before go-live.** The platform cannot know when it "learned" a fact recorded before migration. Earlier closings are rebuilt from Hive snapshot partitions where they exist. Otherwise, the recorded date is marked "unknown before migration", and the archived signed report remains the evidence.

## Change capture, late data and idempotency

| Case | Treatment |
|---|---|
| Ordering | Log position for change capture; source version or update time for extracts; snapshot business date for snapshots, where changes within a day are invisible. Never arrival time |
| Duplicate | Same business key and sequence, ignored |
| Late event | Applied by effective date; affected Gold periods flagged |
| Delete | Closes the current version; physical deletion only for erasure |
| Closed accounting period | Not overwritten; adjustment carried to the next open period, with both views available |
| New field | Captured in a rescue column, alert to the contract owner |
| Breaking change | Pipeline stops for that source |

Automatic schema evolution is allowed in Bronze only. "Self-healing schema" is not a safe goal for Silver, because a renamed premium field would become a silent null.

## Stable name mechanism

The stable name is a Unity Catalog view, read through a SQL warehouse.

| Phase | The view reads | Consumer effect |
|---|---|---|
| 1. Connection move | `ins_<env>_migration.legacy_snapshot`, the Hive product exported to ADLS after each legacy batch | New connection, same legacy figures |
| 2. Data cutover | Gold product | Same connection, new platform figures |
| 3. Rollback | The snapshot again | Same connection; data as old as the last legacy batch plus export |

Separating the two moves makes each problem easy to attribute. The cost is that each consumer changes its connection **before** the data cutover, and that the export must be monitored like a product.

**Not covered:** tools that read HDFS files or HiveServer2 directly. They cannot follow a view, so the inventory lists them and each one is migrated or accepted individually. POC-6 tests this mechanism with real client tools.

## Reconciliation store

Each comparison records product, period, rule version, legacy value, target value, tolerance, status, explanation and approver. It is audit evidence and survives decommissioning.

## Table layout

Silver and Gold use Liquid Clustering with one to four keys, for example policy key and effective date. It is not combined with partitioning or Z-order, which the documentation forbids. Tables intended for a future R2 copy follow [ADR-009](../03-architecture-decisions/ADR-009.md).
