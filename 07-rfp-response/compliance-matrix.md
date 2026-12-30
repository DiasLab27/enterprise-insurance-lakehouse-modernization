# Compliance Matrix

| Family | Requirements | Fully | Partially | Insufficient evidence | Main open point |
|---|---|---|---|---|---|
| Functional | 7 | 3 | 4 | 0 | Hadoop inventory, report list |
| Migration | 4 | 1 | 3 | 0 | Stable name to test, contract and retention dates |
| Governance | 4 | 2 | 2 | 0 | Classification tool, named owners |
| Security | 4 | 3 | 1 | 0 | Outsourcing review |
| Non-functional | 3 | 0 | 2 | 1 | Legacy performance baseline |
| Operations | 3 | 2 | 1 | 0 | Support team |
| Financial | 1 | 0 | 1 | 0 | Prices and volumes |
| Business | 1 | 1 | 0 | 0 | Calendar to confirm |
| **Total** | **27** | **12** | **14** | **1** | |

Coverage: (12 + 14 × 0.5) / 27 = 70 %. Details for each requirement are in the [traceability matrix](../04-technical-validation/requirements-traceability.md).

## Deviations from the earlier design

| Earlier element | Position | Reason |
|---|---|---|
| Purview | Not proposed | Announced end of support |
| Marquez | Deferred | Native lineage covers the target |
| Great Expectations | Replaced | Third rule engine |
| R2 sharing | Deferred | Break-even not shown; layout conflict |
| Managed change capture | Conditional | PostgreSQL connector in public preview |
