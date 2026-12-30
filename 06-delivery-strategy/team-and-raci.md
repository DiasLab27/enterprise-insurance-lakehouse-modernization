# Team and RACI

| Role | Allocation, hypothesis | Main responsibility |
|---|---|---|
| Lead data architect | 1.0 | Design, ADRs, cutover criteria |
| Migration lead | 1.0 | Inventory, waves, dual run |
| Data engineers | 2.0 to 3.0 | Ingestion, Silver, conversion |
| Analytics engineers | 1.0 to 2.0 | dbt and reconciliation |
| Platform and security engineer | 1.0 | Foundation and delivery |
| Legacy expert | 0.5 | Existing logic |
| Business owner per wave | 0.2 to 0.4 | Definitions and signature |
| Compliance and data protection | 0.1 | Region, outsourcing, privacy |

## RACI

| Activity | Architect | Migration lead | Data engineering | Platform | Business owner | Security and compliance |
|---|---|---|---|---|---|---|
| Inventory | C | A/R | R | C | C | I |
| Target design | A/R | C | C | C | C | C |
| Conversion | C | A | R | I | C | I |
| Reconciliation rules | C | R | R | I | A | I |
| Difference sign-off | C | R | C | I | A | I |
| Cutover | C | R | R | R | A | C |
| Rollback | C | R | C | R | A | I |
| Access model | C | I | C | R | C | A |
| Decommissioning | C | R | C | R | A | C |

One role is accountable per line. Engineering never signs its own reconciliation.

## Skills to acquire

Unnesting patterns, dbt testing, Unity Catalog administration, cost reading and incident handling. Legacy engineers are trained first: they know the logic, and the end of Hadoop should not mean the end of their role.
