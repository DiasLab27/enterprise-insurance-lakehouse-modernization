# Governance Review

## Assessment

Unity Catalog can enforce rules, but it cannot decide who owns "customer". The hard work is agreeing definitions while both platforms still show different figures.

## Core terms to settle before coding

| Term | Typical disagreement |
|---|---|
| Customer | Policyholder, insured person or payer |
| Active policy | Signed, effective or paid |
| Claim date | Occurrence, declaration or first payment |
| Claim amount | Reserve, paid, net or gross of recovery and reinsurance |
| Exposure | Contract count or time-weighted |

## Lifecycle controls

| Subject | Control |
|---|---|
| Ownership | Business owner and steward per product |
| Classification | Public, internal, personal, special category |
| Quality | Rules and thresholds in the contract |
| Lineage | Native inside the platform, declared outside |
| Retention | Set per record type by legal, not by the platform team |
| Residency | EU region proposed, to confirm |
| Change | Impact check through lineage before a breaking change |

## Regulatory evidence

| Expectation | Evidence produced |
|---|---|
| Data used in reserves is complete and accurate | Reconciliation and quality reports by period |
| Expert adjustments are visible | Adjustment recorded as data with author and reason |
| A past report can be explained | Bitemporal query and code version |
| Providers are controlled | Third-party register, exit plan and test |
| Personal data is minimised | Access matrix, share review |

This is design support, not a legal opinion. Compliance and actuarial functions decide.

## Operating rhythm

| Forum | Frequency | Decision |
|---|---|---|
| Wave board | Weekly | Differences, cutover, rollback |
| Domain council | Monthly | Definitions, contracts |
| Architecture review | Monthly | Exceptions and ADRs |
| Access review | Quarterly | Grants and partners |

Details are in the [operating model](../06-delivery-strategy/data-mesh-operating-model.md).
