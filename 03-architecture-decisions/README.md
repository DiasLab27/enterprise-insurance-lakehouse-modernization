# Architecture Decision Records

Status "accepted at design" means decided on paper, with evidence stated. None has been confirmed by operation.

| ADR | Decision | Question answered |
|---|---|---|
| [001](ADR-001.md) | Azure Databricks lakehouse | Why this platform? |
| [002](ADR-002.md) | Domain waves with dual run | Why not migrate everything at once? |
| [003](ADR-003.md) | Pipelines to Silver, dbt to Gold | Why two transformation tools? |
| [004](ADR-004.md) | Unity Catalog, no new Purview | Who governs? |
| [005](ADR-005.md) | Native lineage, Marquez deferred | Is another lineage service needed? |
| [006](ADR-006.md) | Snapshot or managed change capture, by source | How is PostgreSQL ingested? |
| [007](ADR-007.md) | Two quality engines and real quarantine | Where are rules enforced? |
| [008](ADR-008.md) | Native sharing, R2 behind a break-even | How do partners read data? |
| [009](ADR-009.md) | Liquid Clustering except on R2 candidates | How are tables laid out? |
| [010](ADR-010.md) | Terraform for foundations, bundles for workloads | Who deploys what? |
| [011](ADR-011.md) | Federated ownership on one platform | How much data mesh? |

Scored comparisons are in [alternatives](../02-architecture/architecture-alternatives.md).
