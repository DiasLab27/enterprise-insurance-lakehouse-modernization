# Technical Proposal

*Response to an anonymised request, prepared as an independent portfolio study.*

## 1. Understanding of the challenge

The organisation needs a modern platform but cannot stop its calendar. Business continuity, quality, security and cost compete for the same months. The proposal orders them: first keep figures right, then keep dates, then release cost.

## 2. Solution

A lakehouse on Azure with technical transformation in declarative pipelines, business transformation in dbt and one governance point. A temporary migration layer compares old and new products and hides the platform change behind stable names. See the [high-level design](../02-architecture/high-level-design.md).

## 3. Key arguments

| Requirement | Decision | Mechanism | Benefit | Trade-off | Evidence | Validation |
|---|---|---|---|---|---|---|
| Continuity | Domain waves | Dual feed and stable names | Small, reversible change | Overlap cost | Design comparison | Rollback drill |
| Functional parity | Five-level reconciliation | Keys, totals, rows and business results | Differences are explained | Business time | Method | Signed pilot |
| Clear ownership | Silver contract | One batch identifier and gate | No mixed batches | Two tools | ADR-003 | Contract test |
| Reliable amounts | One table per repeating group | Sums before and after | No multiplied premium | More joins | Data model | POC-4 |
| Governance | Unity Catalog | Filters, masks, native lineage | One enforcement point | Vendor dependency | Official documentation | Access matrix |
| Secure delivery | Federated identity | Short-lived tokens | No stored secret | Initial set-up | Official documentation | POC-1 |
| Partner access | View per partner | Recipient property | One controlled copy | Egress | Official documentation | Isolation test |
| Cost control | Overlap plan and break-even | Tags, end dates | Sponsor sees real saving date | Late benefit | Cost model | Monthly report |

## 4. Non-functional strategies

- **Security:** four target zones plus the legacy zone; rebuilt permissions ([review](../04-technical-validation/security-review.md)).
- **Scalability:** isolated compute and priority to claims at peak ([review](../04-technical-validation/scalability-review.md)).
- **Reliability:** effectively-once processing and a different recovery strategy for each period ([recovery](../05-production-readiness/disaster-recovery.md)).
- **Governance:** business owners sign; platform enforces ([model](../06-delivery-strategy/data-mesh-operating-model.md)).
- **FinOps:** formulas and dated price sources; no invented total ([review](../04-technical-validation/finops-review.md)).

## 5. Delivery

Ten work packages and 785 person-days of direct effort under illustrative assumptions. Over 21 to 22 months, driven by closing cycles, the funded team represents about 2,300 to 3,300 person-days. The plan is recalculated after inventory and after the pilot ([playbook](../06-delivery-strategy/from-scratch-playbook.md)).

## 6. Main risks

Hidden consumers, unexplained regulatory differences, data exposure and stale rollback. Each has an owner in the [register](../05-production-readiness/risk-register.md).

## 7. Assumptions and exclusions

EU region, sources can produce two extracts, business owners available, no change of core systems. Excluded: replacement of source applications, actuarial model redesign and legal opinion.

## 8. Acceptance

All in-scope products signed, all legacy workloads retired or retained with an owner, one closing run by operations alone, and a regional restore completed before final closure.

## 9. Recommendation

Approve discovery and the pilot only. A fixed price for seven domains before inventory would be a guess.
