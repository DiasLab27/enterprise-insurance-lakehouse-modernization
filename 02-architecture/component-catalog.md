# Component Catalogue

| Component | Responsibility | Owner | Failure effect | Recovery | Phase |
|---|---|---|---|---|---|
| Landing | Keep original deliveries | Platform | New data delayed | Producer resend | Foundation |
| Auto Loader | Discover and load new files | Data engineering | Backlog | Checkpoint resume | Pilot |
| Database connector | Capture changes | Data engineering | Source log grows; possible source impact | Resume, or snapshot | Conditional |
| Declarative pipelines | Bronze, Silver, quarantine | Data engineering | Silver stale | Replay | Pilot |
| dbt project per domain | Gold products | Domain team | Product stale | Previous version | Pilot |
| Unity Catalog | Access, lineage, discovery | Platform; policies by domain | Reads refused | Managed service | Foundation |
| Reconciliation service | Compare and record | Migration team | Cutover blocked | Re-run | Pilot, temporary |
| Stable consumer views | Hide platform change | Platform | Consumers affected | Repoint | Pilot, temporary |
| Delta Sharing | Partner access | Platform, domain | Partner access lost | Managed service | Wave 7 |
| Azure DevOps, Terraform, bundles | Delivery | Platform | No change possible; run continues | Manual emergency procedure | Foundation |
| Hadoop | Legacy products | Legacy operations | Dual run stops | Existing procedures | Until last wave |

## Single points of failure

| Item | Treatment |
|---|---|
| Region | Data copied to a paired region; workspace rebuilt from code |
| Few people who understand legacy jobs | Interview and pair during inventory; retention plan before announcement |
| One orchestration job per product | Idempotent steps, resume from failed step |
| PostgreSQL replication slot | Alert on retained log size, finite retention limit |
