# Go / No-Go and Architecture Review Board Assessment

This is a self-assessment from several viewpoints, not an external validation.

## Design decision: Conditionally approved

| Reviewer view | Position | Condition |
|---|---|---|
| Chief architect | Approve | Compare Fabric during discovery |
| Migration lead | Conditional | Inventory before the plan is priced |
| Security | Conditional | B-02, B-03 and B-05 closed |
| Finance and actuarial | Conditional | Tolerances written before results are seen |
| Reliability | Conditional | Restore drill before decommissioning |
| FinOps | Conditional | Overlap line approved |

## Production decision: No-Go

Four critical risks and eight blockers are open.

## Checklist for one domain cutover

| Area | Criterion | State |
|---|---|---|
| Data | Five reconciliation levels passed, differences signed | Open |
| Consumers | All known consumers tested on the stable name | Open |
| Security | Access matrix passed | Open |
| Performance | Critical workloads inside the window | Open |
| Rollback | Rehearsed in less than one hour | Open |
| Calendar | Outside the freeze: five working days before a monthly closing, ten before a quarterly or annual one, until figures are signed | Open |
| Operations | On-call and runbooks ready | Open |
| Cost | Overlap end date set | Open |

**Go** requires every line. **Conditional Go** accepts only documented differences without effect on regulatory, reserve or customer amounts. A critical risk without control stops the cutover whatever the score.
