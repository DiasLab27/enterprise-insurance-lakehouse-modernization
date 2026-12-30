# Production Blockers

| ID | Blocker | Blocks | Closing evidence | Owner |
|---|---|---|---|---|
| B-01 | Inventory and dependencies unknown | Wave plan | Signed inventory | Migration lead |
| B-02 | Region, residency and outsourcing review | Any real data | Signed review | Compliance |
| B-03 | Stored secrets in the prototype delivery | Any environment | POC-1 and secret scan | Platform |
| B-04 | Dropped rows, wrong deduplication and code that cannot run in the prototype (F-01 to F-04, F-11) | Pilot | One complete run on synthetic data; tests 3, 4 and 6 pass | Data engineering |
| B-05 | Customer identifier in a product announced for partners (F-05) | Sharing | Corrected product and review | Domain, security |
| B-06 | No signed reconciliation | Cutover | Parity record | Business owner |
| B-07 | Rollback never rehearsed | Cutover | Drill report | Platform |
| B-08 | No legacy performance baseline | Critical waves | Measured comparison | Platform |

Eight blockers. B-01 to B-05 must close before real data is processed or shared.
