# Architecture Overview

## In one paragraph

Source systems feed **both** platforms during migration. On the target, files land unchanged in ADLS Gen2. Declarative pipelines build Bronze and Silver, isolate invalid rows and unnest policy and claim structures without multiplying amounts. dbt builds business products in Gold. Unity Catalog controls access and records lineage. A reconciliation service compares each product with its Hadoop equivalent. Consumers read a stable name, and that name changes platform only after the business owner signs.

## Principles

| Principle | Consequence |
|---|---|
| Continuity first | Regulatory reporting moves last and with the longest dual run |
| Migrate products, not files | Unit of work is a product with its consumers |
| Do not carry waste | Retire before converting |
| Both platforms fed from sources | Rollback stays possible because legacy stays current |
| One rule, one place | Technical rules in pipelines, business rules in dbt |
| Fewer governance tools | One enforcement point |
| Overlap has an end date | Each wave has a decommission date and an owner |

## Context

```mermaid
flowchart LR
  POL[Policy systems] --> T
  CLM[Claims systems] --> T
  EXT[Partner files and APIs] --> T
  POL --> H[(Hadoop legacy)]
  CLM --> H
  EXT --> H
  T((Insurance<br/>lakehouse)) --> R{{Reconciliation}}
  H --> R
  R --> OWN[Business owners sign]
  T --> BI[Actuarial, risk, finance]
  T --> REG[Regulatory reporting]
  T --> PAR[Reinsurers and brokers]
```

## Layers

| Layer | Responsibility | Owner | Not allowed |
|---|---|---|---|
| Landing | Original bytes, short retention with archive | Platform | Parsing or conversion |
| Bronze | Parsed, typed as text where doubtful, delivery metadata | Data engineering | Dropping invalid rows |
| Quarantine | Rows with reason and rule version | Data engineering, domain owner decides | Direct publication |
| Silver | Conformed entities, history, unnested structures | Data engineering | Business scoring |
| Gold | Business definitions and products | Domain team | Reading Bronze |
| Share | Partner-specific views | Domain and security | Customer-level data without a contract |

See the [high-level design](high-level-design.md), [low-level design](low-level-design.md) and the [handoff contract](lakeflow-to-dbt-handoff.md).
