# Operational Excellence

## Indicators

| Indicator | Definition | Proposed target | Why |
|---|---|---|---|
| Product freshness | Products published before agreed time | 99 % monthly | One late day in 100 for daily products |
| Row accounting | Received = valid + rejected + duplicates | 100 % | Any other value is a loss |
| Reconciliation backlog | Unexplained differences older than five days | 0 before cutover | Protects the calendar |
| Quarantine age | Oldest untreated row | 5 working days | Avoids a hidden dump |
| Critical alert response | Acknowledgement in service hours | 30 minutes | To adapt to the support model |
| Retained source log | Size kept for change capture | Below agreed disk share | Protects the core system |

The error budget for freshness is used for planned change. When it is consumed, only reliability changes are released until the next month.

## Correlation

One batch identifier runs from extraction to published product, reconciliation record and cost tag.

## Runbooks

| ID | Situation | First action |
|---|---|---|
| RB-1 | Control total differs | Stop publication, compare file and source totals |
| RB-2 | Quarantine peak | Group by rule and source, contact owner |
| RB-3 | Replication log grows | Resume consumer; if above limit, drop slot and reload |
| RB-4 | Product wrong after cutover | Decide within the hour: explain or return to legacy |
| RB-5 | Partner reports missing data | Check recipient property and view version |
| RB-6 | Cost alert | Identify tag, stop non-critical compute |

## Delivery pipeline

```mermaid
flowchart LR
  C[Change] --> V[Contract and policy checks]
  V --> U[Unit and dbt tests<br/>small data]
  U --> D[Deploy to test]
  D --> R[Reconciliation on frozen set]
  R --> A{Owner and<br/>platform approval}
  A -- yes --> P[Production, previous version kept]
  A -- no --> C
```

Foundation changes follow a separate path with a reviewed plan. A failed security step stops the pipeline; it is never a warning.

## Tests

| Type | Example |
|---|---|
| Unit | Claim movement sign rules |
| Contract | Rename a required field and expect refusal |
| Integration | One day of synthetic policies end to end |
| Regression | Reconciliation against a frozen month |
| Load | Catastrophe peak at x10 |
| Security | Broker A tries to read broker B |
| Recovery | Restore and rollback drills |

## Handover

Operations shadow the first cutover, lead the second with support and run the third alone. The migration team leaves a domain after one complete closing without its help.
