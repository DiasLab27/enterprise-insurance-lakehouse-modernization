# High-Level Design

This is the **recommended target**, including the temporary coexistence view. It has not been deployed.

## Containers

```mermaid
flowchart TB
  SRC[Files, API extracts,<br/>PostgreSQL snapshots] --> LND
  subgraph AZ[Azure region]
    LND[(Landing<br/>original bytes)] --> ING[Auto Loader]
    ING --> BRZ
    CDC[Change capture or events<br/>only if a trigger is met] -.-> BRZ
    subgraph DP[Declarative pipelines]
      BRZ[(Bronze)] --> CHK{Expectations}
      CHK -- valid --> SLV[(Silver)]
      CHK -- invalid --> QUA[(Quarantine)]
    end
    SLV --> DBT[dbt on SQL warehouse]
    DBT --> GLD[(Gold products)]
    GLD --> SHV[Partner views]
    SHV --> SHR[Delta Sharing]
    GLD --> BI[BI, actuarial, ML]
    UC{{Unity Catalog}} -.-> DP
    UC -.-> GLD
    UC -.-> SHR
    MON[Monitoring and cost tags] -.-> DP
  end
  SHR --> PRT[Partners]
  QUA --> OWN[Owner decides:<br/>fix at source and resend]
  OWN --> SRC
```

## Coexistence during migration

```mermaid
flowchart LR
  S[Sources] --> H1[Hadoop ingestion]
  S --> A1[Target ingestion]
  H1 --> HV[(Hive products)]
  A1 --> GP[(Gold products)]
  HIST[Historical HDFS data] -- one-time copy --> A1
  HV --> REC{{Reconciliation}}
  GP --> REC
  REC --> SIG[Signed parity]
  SIG --> SW[Stable consumer name]
  HV -- export after each batch --> SNP[(Legacy snapshot<br/>on ADLS)]
  SNP -- before cutover and on rollback --> SW
  GP -- after cutover --> SW
  SW --> C[Consumers]
```

The legacy side continues to be fed after cutover until the rollback window closes. That is the price of a real rollback.

## Trust boundaries

```mermaid
flowchart LR
  subgraph Z1[External]
    P[Partners and producers]
  end
  subgraph Z2[Ingestion]
    L[Landing and quarantine]
  end
  subgraph Z3[Core]
    C[Bronze and Silver<br/>personal data]
  end
  subgraph Z4[Products]
    G[Gold with masks and filters]
  end
  subgraph Z5[Legacy]
    H[Hadoop, own security model]
  end
  P -- federated or mutual auth --> L
  L -- service identity --> C
  C -- domain roles --> G
  G -- aggregated views --> P
  H -- controlled copy, read-only --> C
```

The Hadoop boundary is easily forgotten. Its permissions are often broader than the target's. A copied file must not inherit them blindly.

## Deployment

```mermaid
flowchart TB
  ADO[Azure DevOps] -- federated token --> D[Dev workspace]
  ADO --> T[Test workspace]
  ADO -- approval --> P[Production workspace]
  subgraph SUBP[Production subscription]
    P --> ADLS[(ADLS Gen2<br/>private endpoints)]
    P --> KV[Key Vault]
    P --> LA[Log Analytics]
  end
  UC[(One Unity Catalog metastore<br/>per region)] -.-> D
  UC -.-> T
  UC -.-> P
  ADLS --> SEC[(Paired-region copy)]
```

The metastore is shared in a region, so environment isolation comes from separate catalogs, storage accounts, identities and workspace bindings, not from separate metastores.

## Failure and recovery

```mermaid
flowchart TD
  E[Failure] --> K{Where?}
  K -- ingestion --> R1[Replay from landing]
  K -- Silver logic --> R2[Redeploy previous version, rebuild from Bronze]
  K -- Gold logic --> R3[Restore table version, redeploy previous bundle]
  K -- after cutover, business error --> R4[Point stable name to legacy snapshot]
  R4 --> RC[Reopen reconciliation]
```
