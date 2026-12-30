# Integration Validation

References are listed in [official documentation](../10-references/official-documentation.md), consulted on 30 December 2026. No integration was tested for this study.

| Source | Target | Mechanism | Supported configuration | Version | Authentication | Format | Failure handling | Security | Reference | Status | Proof of concept |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ADLS Gen2 | Bronze | Auto Loader | Standard file ingestion | Current | Managed identity | JSON, CSV, Parquet | Checkpoint | Private endpoint | Vendor feature, page not read | UNVERIFIED | Pilot |
| PostgreSQL | Bronze | Lakeflow Connect | Version 13+, primary, logical replication | Public preview | Replication user | Change records | Slot retained; manual removal | Minimum rights | D-01 | CONDITIONALLY SUPPORTED | POC-2 |
| Kafka | Bronze | Streaming read | To confirm | To pin | To confirm | Events | Offsets | Broker access | Not read | UNVERIFIED | If approved |
| Pipelines | dbt | Job dependency and Silver contract | Own design | n/a | Service principals | Delta | Gate stops dbt | Schema scope | ADR-003 | CUSTOM INTEGRATION REQUIRED | Pilot |
| dbt | Gold | dbt-databricks | Clustering option since 1.6.2; merge strategy | Pin | Service principal | Delta | Previous version kept | Schema scope | D-02 | DOCUMENTED SUPPORT | None |
| Hive metastore | Unity Catalog | Metastore federation | Hive 0.13, 2.3 or 3.1 on listed databases; external one is read-only | Current | Connection object | Metadata | Query fails | Unity Catalog grants | D-03 | CONDITIONALLY SUPPORTED | POC-3 |
| HDFS | ADLS Gen2 | Appliance or distributed copy | Documented migration paths | Current | Storage identity | Files | Re-run, checksum | Permissions remapped | D-04 | DOCUMENTED SUPPORT | Pilot |
| Parquet | Delta | In-place conversion or clone | Partitioned data must be registered; incremental clone in preview | Current | Service principal | Parquet | Re-run | Copy rights | D-05 | CONDITIONALLY SUPPORTED | Pilot |
| Gold | Partner | Delta Sharing | Views and recipient properties | Current | Federated identity or token | Delta | Partner retry | View per partner | D-06 | DOCUMENTED SUPPORT | Access test |
| Gold | Cloudflare R2 | Scheduled deep clone | Compatible layout required; Azure case not explicit | Runtime 14.3+ | R2 credential | Delta | Re-run | Policies re-applied | D-07 | CONDITIONALLY SUPPORTED | POC-5 |
| Azure DevOps | Databricks | Federated token | Azure DevOps documented | Current | OIDC | Token | Fail closed | No secret | D-08 | DOCUMENTED SUPPORT | POC-1 |
| Unity Catalog | Purview | Scan | Documented with limits; new governance accounts closed | Until 12 Nov 2027 | Token or principal | Metadata | Re-run | Metadata only | D-09 | NOT SUPPORTED for a new account | Removed |
| Pipelines | Marquez | OpenLineage listener | Initialisation script described; managed pipeline case not shown | Old page | API key | Events | Lost events | Private network | D-10 | UNVERIFIED | Deferred |
| Hadoop jobs | Unity Catalog lineage | External lineage objects | Manual or API | Current | Principal | Metadata | Re-run | Metadata only | D-11 | CUSTOM INTEGRATION REQUIRED | Pilot |

## Proofs of concept

| ID | Question | Success | If it fails |
|---|---|---|---|
| POC-1 | Can delivery work with private networking and no stored secret? | Bundle and Terraform deployed to test | Short-lived secret in vault, risk accepted |
| POC-2 | Does managed change capture survive a paused consumer without harming the source? | Log growth bounded and alerted | Snapshot from replica |
| POC-3 | Can copied Hive tables be read through federation? | Ten tables of five formats read correctly | Convert before exposure |
| POC-4 | Do nested policies and claims reconcile to the cent after unnesting? | Equal sums by policy, period and movement type | Review model |
| POC-5 | Can an R2 replica be cloned from Azure, shared, revoked and refreshed? | All four steps, measured cost | Remain on native sharing |
| POC-6 | Can the real client tools read a stable view over JDBC or ODBC, and does repointing it change data without a client change? | Every inventoried tool type switches and returns within one hour | Migrate that tool individually, or keep it on legacy until its report is rebuilt |
