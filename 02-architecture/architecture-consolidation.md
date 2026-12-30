# Architecture Consolidation

## Inputs

| Version | Source | Nature |
|---|---|---|
| I1 | SRC-INS-001 | Written target design |
| I2 | SRC-INS-002 | Diagram of the same platform with delivery and distribution |
| I3 | SRC-INS-003 | Author's prototype repository: infrastructure, pipelines, dbt, quality, lineage and sharing code |
| P1 | SRC-PLT-001 | Generic data product platform with environments and policy-as-code |

I found no evidence that the prototype was deployed or run in full. Its value is that it reveals problems a diagram hides.

## Version reading

### I1, written design
- **Strong:** clear separation between pipelines (Bronze, Silver) and dbt (Gold); identity without secrets; two sharing modes.
- **Weak:** Hadoop appears in the pitch, but there is no migration design at all. Sharing on R2 is described as free of egress, although copying to R2 leaves Azure and is charged once.

### I2, diagram
- **Strong:** shows environments, platform team and consumers.
- **Weak:** the "invalid data" arrow passes through the deployment box; quarantine points to the catalogue as if it were publishable; Purview appears twice; the lineage service of I1 is absent.

### I3, prototype
- **Strong:** modular infrastructure, virtual network injection, managed identities, documented limitations.
- **Weak:** storage remains publicly reachable despite the injected network; see findings below.

### P1, generic platform
- **Strong:** contract validation and policy checks before deployment.
- **Weak:** no migration, no insurance semantics.

## Findings from reviewing the prototype

| ID | Finding | Consequence | Correction in the target |
|---|---|---|---|
| F-01 | Customer deduplication on a stream uses the customer key only, so the first version seen wins | Later corrections are lost | Change-aware merge ordered by source sequence |
| F-02 | Policy deduplication includes the ingestion timestamp | The same policy delivered twice remains twice | Business key plus source version |
| F-03 | Quarantine exists only at ingestion and only for required text fields. Later, rows with a missing key are dropped in Bronze and Silver, while the text says they are quarantined | Only a count remains; the rows and the reason are lost | Explicit quarantine flow with counted reconciliation |
| F-04 | Negative claim amounts are set to null before the validity rule runs | The rule can never fail, and recoveries may legitimately be negative | Keep the value, model movement type, flag |
| F-05 | A product described as "no PII" contains one row per customer and inception year, with the customer identifier. Only internal recipients are configured, but the comment announces external partners | Personal data would leave the platform once a partner is added | Aggregate, or contract for personal data |
| F-06 | Delivery uses a client secret and a personal token, while the design promises none | Promise not met | Federated identity |
| F-07 | Two documents disagree on whether an OpenLineage listener works in declarative pipelines | Unverified dependency | Native lineage |
| F-08 | Gold tables use partition settings written in the BigQuery adapter's form, and no clustering despite the written design | Behaviour uncertain | Liquid clustering through supported configuration |
| F-09 | Each run replaces the Gold tables, then enables change feed again | The feed may be unusable across that version, or show everything as changed | Incremental merge where change feed is offered |
| F-10 | Recipient creation errors are logged as warnings | A failed permission change looks successful | Fail the deployment |
| F-11 | The code cannot run as written: ingestion writes Delta, but Auto Loader is asked to read Delta files, a format it does not support; one source lacks the key that Silver requires; a disclaimer row before a header is announced but not skipped; a shell script is launched as a Python task | No end-to-end execution was possible in this state | Land original files, read them with Auto Loader, test the whole path in delivery |

These are design-review findings obtained by reading, not by execution.

## Contradictions resolved

| Topic | Contradiction | Resolution |
|---|---|---|
| Lineage | Native, Purview and Marquez together | Native Unity Catalog lineage, [ADR-005](../03-architecture-decisions/ADR-005.md) |
| Catalogue | Unity Catalog and Purview | Unity Catalog, [ADR-004](../03-architecture-decisions/ADR-004.md) |
| Quality | Landing framework, pipeline expectations and dbt tests | Two engines, [ADR-007](../03-architecture-decisions/ADR-007.md) |
| Distribution | Liquid Clustering everywhere and R2 sharing | Documented conflict, [ADR-008](../03-architecture-decisions/ADR-008.md) |
| Immutable landing | "Raw files as received", yet rewritten as Delta | Keep original bytes, then parse |

## States of the architecture

Original: I1 to I3. Consolidated: the [matrix](consolidation-matrix.md). Recommended target: the [high-level design](high-level-design.md). MVP: the [pilot domain](../06-delivery-strategy/mvp-to-enterprise.md). Extensions: R2 distribution, cross-tool lineage service and wider domain autonomy, each with a trigger.

The whole migration design is an **addition of this study**.
