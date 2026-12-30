# Enterprise Insurance Lakehouse Modernization

**How can a historical data estate move to an enterprise lakehouse without compromising business continuity, data quality, security and cost control?**

> Independent architecture case study and professional portfolio. It was not commissioned by any organisation. It describes a target and a migration method that have **not** been deployed, and contains no implementation code.

## Executive summary

An insurer can copy its Hadoop files in weeks. Proving that every premium, claim and regulatory figure is still right takes longer. This study therefore treats the migration as a controlled business change: one domain at a time, both platforms fed from the sources, and a business signature before each cutover.

It consolidates earlier designs and a prototype by the author. The review found eleven defects in that prototype, including rows dropped without quarantine, a customer identifier in a view announced for partners, and pipelines that cannot run as written. They are documented and corrected in the target.

| Result | Value | What it means |
|---|---|---|
| Design coverage | 70 % of 27 requirements | [Method and gaps](04-technical-validation/requirements-traceability.md) |
| Design readiness | 3.3 / 5 | Ready for discovery and a pilot |
| Operational readiness | 0.7 / 5 | No evidence of a complete run |
| Self-assessed board decision | Design conditionally approved, production **No-Go** | [Assessment](05-production-readiness/go-no-go-assessment.md) |

## Business problem

Policies live for decades, amounts are nested, closings have fixed dates, and partners depend on extracts. The size, version and dependencies of the Hadoop estate are **unknown**, so the study provides an inventory method and does not invent figures.

## Architecture

![Platform architecture: insurance sources land in Azure storage, flow through governed pipelines and dbt, and serve business users and partners](02-architecture/diagrams/platform-architecture.png)

**[Architecture on one page](ARCHITECTURE.md)**: context, both diagrams, and why each choice was made for scalability, robustness, cost and optimisation, with possible extensions.

## Key decisions

| Decision | Reason | Accepted cost |
|---|---|---|
| [Domain waves with dual run](03-architecture-decisions/ADR-002.md) | An owner can sign a domain, not a technical layer | Overlap of two platforms |
| [Contract between pipelines and dbt](03-architecture-decisions/ADR-003.md) | Data rules and business rules have different owners | Two tools |
| [No new Purview](03-architecture-decisions/ADR-004.md) | Vendor support ends in November 2027 | Weaker view outside the platform |
| [Snapshot before change capture](03-architecture-decisions/ADR-006.md) | Analytics must not endanger the policy system | Daily freshness |
| [R2 only above a break-even](03-architecture-decisions/ADR-008.md) | A copy is not free | Egress on external reads |

## Highlights

- **Continuity.** Rollback changes a name and does not require restoring data, because legacy stays fed until the window closes. The mechanism is untested and does not cover tools that read Hadoop directly.
- **Data quality.** Every received row is valid, quarantined or a counted duplicate.
- **Security and governance.** Access is rebuilt from roles. Permissions are not copied from Hadoop.
- **Scalability.** Designed for scalability with isolated workloads; claims peaks after a catastrophe are the sizing case. No load test was run.
- **FinOps.** The overlap cost is explicit. Savings start when legacy capacity is released.

## Trade-offs to discuss

Longer overlap against reversibility. Daily data against source safety. Platform features against portability. Reproducing an old error first against correcting it at once.

## Main risks

| Risk | Mitigation |
|---|---|
| Hidden consumers | Read logs over a quarterly closing; signed list of annual processes |
| Unexplained regulatory difference | Last wave, two parallel closings |
| Personal data leaving the platform | Share review and minimum group size |
| Rollback to a stale legacy | Dual feed until signature |

Full [risk register](05-production-readiness/risk-register.md) and [blockers](05-production-readiness/production-blockers.md).

## Roadmap

Discovery, foundation, policies as pilot, claims, customer 360, risk, fraud, regulatory reporting, partner sharing, closure. Illustrative **direct** effort: 785 person-days, with the pilot reached after 215. Funded team capacity is higher: about 2,300 to 3,300 person-days, and 700 to 1,000 to the end of the pilot. See the [waves](06-delivery-strategy/migration-waves.md) and [roadmap](06-delivery-strategy/implementation-roadmap.md).

## Reading paths

| Reader | Time | Path |
|---|---|---|
| Recruiter or executive | 5 min | This page, then sections 1 and 2 of the [architecture page](ARCHITECTURE.md) and the [executive summary](07-rfp-response/executive-summary.md) |
| Technical hiring manager | 15 min | [Architecture page](ARCHITECTURE.md), [Overview](02-architecture/architecture-overview.md), [migration strategy](06-delivery-strategy/hadoop-migration-strategy.md), [ADRs](03-architecture-decisions/README.md) |
| Principal architect | 45 min | [Consolidation and prototype findings](02-architecture/architecture-consolidation.md), [low-level design](02-architecture/low-level-design.md), [reconciliation](06-delivery-strategy/data-reconciliation.md), [integration validation](04-technical-validation/integration-validation.md), [failure modes](05-production-readiness/failure-mode-analysis.md) |

## Repository map

| Folder | Content |
|---|---|
| [01-business-context](01-business-context/business-problem.md) | Problem, [requirements](01-business-context/requirements.md), [success criteria](01-business-context/success-criteria.md) |
| [02-architecture](02-architecture/architecture-overview.md) | [High-level design](02-architecture/high-level-design.md), [components](02-architecture/component-catalog.md), [alternatives](02-architecture/architecture-alternatives.md), [handoff](02-architecture/lakeflow-to-dbt-handoff.md), [partner distribution](02-architecture/partner-data-distribution.md) |
| [03-architecture-decisions](03-architecture-decisions/README.md) | Eleven ADRs |
| [04-technical-validation](04-technical-validation/requirements-traceability.md) | Traceability, [security](04-technical-validation/security-review.md), [scalability](04-technical-validation/scalability-review.md), [performance](04-technical-validation/performance-review.md), [reliability](04-technical-validation/reliability-review.md), [governance](04-technical-validation/governance-review.md), [FinOps](04-technical-validation/finops-review.md), [operations](04-technical-validation/operational-excellence.md) |
| [05-production-readiness](05-production-readiness/production-readiness-scorecard.md) | [Design score](05-production-readiness/design-readiness-scorecard.md), [validation plan](05-production-readiness/validation-plan.md), [recovery](05-production-readiness/disaster-recovery.md) |
| [06-delivery-strategy](06-delivery-strategy/from-scratch-playbook.md) | Migration dossier, [MVP](06-delivery-strategy/mvp-to-enterprise.md), [operating model](06-delivery-strategy/data-mesh-operating-model.md), [team](06-delivery-strategy/team-and-raci.md), [first 90 days](06-delivery-strategy/30-60-90-day-plan.md) |
| [07-rfp-response](07-rfp-response/technical-proposal.md) | Proposal, [compliance](07-rfp-response/compliance-matrix.md), [value](07-rfp-response/business-value.md), [differentiators](07-rfp-response/architecture-differentiators.md) |
| [10-references](10-references/assumptions.md) | [Sources](10-references/anonymized-source-inventory.md), assumptions, [documentation](10-references/official-documentation.md), [glossary](10-references/glossary.md) |

## Author

Said Mohamed, Data & AI Architect.
