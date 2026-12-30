# End-to-End Data Flow

## A claim movement

```mermaid
sequenceDiagram
  autonumber
  participant S as Claims system
  participant H as Hadoop
  participant L as Landing
  participant B as Bronze
  participant Q as Quarantine
  participant V as Silver
  participant G as Gold claims
  participant R as Reconciliation
  participant O as Claims owner
  S->>L: Extract with control totals
  S->>H: Same extract
  L->>B: Parse, keep nested form
  B->>V: Valid movements, unnested
  B->>Q: Invalid rows with reason
  V->>G: Business definitions
  G->>R: Totals and keys
  H->>R: Hive product snapshot
  R->>O: Differences grouped by cause
  O->>R: Explain or refuse
```

Control equation at each run: **received = valid + quarantined + duplicates**, in rows and in amount.

## Cutover of one product

```mermaid
sequenceDiagram
  participant O as Owner
  participant P as Platform team
  participant N as Stable name
  participant C as Consumers
  O->>P: Parity signed
  P->>C: Notice and test window
  P->>P: Freeze change on both sides
  P->>N: Point to Gold
  P->>C: Confirm reads and figures
  alt problem in rollback window
    P->>N: Point to legacy snapshot
    P->>O: Reopen reconciliation
  else window ends
    O->>P: Approve legacy retirement
  end
```

## Control and metadata flows

| Flow | From | To | Note |
|---|---|---|---|
| Orchestration | Lakeflow job | Pipeline, gate, dbt, publication | One batch identifier |
| Access | Entra groups through SCIM | Unity Catalog | No direct user grants |
| Lineage | Pipelines and SQL | Unity Catalog | Native |
| Lineage outside Databricks | Legacy and source systems | External lineage objects | Manual or API; not in lineage system tables |
| Cost | Tags | Billing tables and dashboard | Domain and product |
| Deployment | Azure DevOps | Terraform, then bundle | Separate pipelines |
