# From-Scratch Playbook

Efforts are person-days for an **illustrative** scope of seven domains and medium complexity (E4). They must be recalculated after the inventory.

| Phase | Goal | Deliverable | Decisions | Dependencies | Responsible | Main risk | Exit criterion | Effort |
|---|---|---|---|---|---|---|---|---|
| 1. Discovery | Know what must move and when | Inventory, dependency graph, contract dates, report calendar | Retire list, region, platform confirmation | Access to logs and experts | Architect, migration lead | Hidden jobs | 95 % of reads have an owner | 45 |
| 2. Foundation (W0) | Safe, reproducible platform | Landing zone, delivery, catalogs, reference data, reconciliation service | ADR-001, 004, 010 | Region review | Platform lead | Private networking delay | POC-1 passed | 80 |
| 3. Pilot (W1) | Prove method on policies | Products, reconciliation, cutover rehearsal | ADR-003, 006, 007 | Policy owner | Data architect | Nested model error | Signed parity, rollback under one hour | 90 |
| 4a. Claims (W2) | Move highest-use domain | Claims products | Definition of amount | Policies | Domain team | Closing impact | One closing signed | 110 |
| 4b. Customer 360 (W3) | Rebuild shared customer view | Matching rules, product | Definition of customer | W1, W2 | Domain team | Wrong merges | Reviewed sample | 80 |
| 4c. Risk (W4) | Move actuarial products | Risk products | Bitemporal scope | W2 | Actuarial team | Model differences | Signature | 90 |
| 4d. Fraud (W5) | Move features and scores | Fraud product | Human review rule | W2, W3 | Fraud team | Different alerts | Case comparison | 70 |
| 4e. Regulatory (W6) | Move reports | Report datasets, evidence | Adjustment rule | W4 | Finance | Missed deadline | Two closings | 140 |
| 4f. Partners (W7) | Replace extracts | Shares by partner | Authentication by partner | W2 | Platform, domain | Data exposure | Isolation test | 40 |
| 5. Closure | Release legacy cost | Archive, erase evidence, handover | Point of no return | Rollback windows closed | Sponsor | Late reader | No access for one cycle | 40 |

Total: 45 + 80 + 90 + 110 + 80 + 90 + 70 + 140 + 40 + 40 = **785 person-days**. The pilot is reached after **215**.

**Effort is not budget.** These figures are direct task effort. Six to eight people funded for the 21 to 22 months of the [roadmap](implementation-roadmap.md) represent about 2,300 to 3,300 person-days, at 18 to 19 working days a month. To the end of the pilot, the figure is about 700 to 1,000. The difference pays for closing calendars, waiting for signatures, legacy support, incidents and rework. A budget request must use the funded figure or show how the team shrinks between waves.

Assumptions: six to eight delivery people, business time not included, test data available, and no fundamental change to source systems.

## How I start from a blank page

1. Ask which date is impossible to miss. The closing calendar shapes everything.
2. Ask who would call first if Hadoop stopped tomorrow.
3. Read logs before documents.
4. Draw sources, products and consumers. Leave the middle empty.
5. Remove unused work.
6. Choose the pilot, then the platform details.
7. Write rollback before cutover.

## Where the effort goes

Reconciliation and business agreement take more time than converting SQL. A plan that shows only conversion days is incomplete.
