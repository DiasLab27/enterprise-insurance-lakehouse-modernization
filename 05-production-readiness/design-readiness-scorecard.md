# Design Readiness Scorecard

Scale: 0 absent, 1 identified, 2 partly designed, 3 coherent, 4 detailed with validation criteria, 5 implemented and proven. Weights favour migration, reconciliation and security.

| Dimension | Weight | Score | Why | Evidence missing | Next level needs |
|---|---|---|---|---|---|
| Functional fit | 10 | 4 | Each mandatory need has a mechanism | Owner approval | Pilot |
| Architecture quality | 8 | 4 | Clear layers and removed overlaps | External review | Implementation |
| Migration and continuity | 18 | 3 | Waves, dual run, rollback | Inventory and dependencies | Validated inventory |
| Data quality and reconciliation | 12 | 4 | Five levels, evidence store | Agreed tolerances | Pilot result |
| Scalability | 5 | 3 | Model and thresholds | Volumes | Load test design with real figures |
| Performance | 6 | 2 | Protocol only | Legacy baseline | Baseline and targets |
| Reliability | 8 | 3 | Replay, switch, objectives | Drill plan accepted | Tested restore |
| Security | 12 | 3 | Boundaries and identities | Access matrix by real role | Reviewed low-level security design |
| Governance | 7 | 3 | Terms, roles, forums | Named people | Working council |
| FinOps | 4 | 3 | Overlap and break-even model | Prices and volumes | Costed pilot |
| Observability | 3 | 3 | Indicators and runbooks | Targets agreed | Alerts tested |
| DevOps | 4 | 4 | Tool boundary, gates, prototype to correct | Federated run | Pipeline proof |
| Delivery feasibility | 3 | 3 | Phased effort model | Team | Named staff |

Weighted score: (40 + 32 + 54 + 48 + 15 + 12 + 24 + 36 + 21 + 12 + 9 + 16 + 9) / 100 = 328 / 100 = **3.3 out of 5**.

The score is held down on purpose by migration and performance. Without an inventory, a higher score would hide the main uncertainty.
