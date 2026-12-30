# Insurance Lakehouse: Architecture on One Page

> Independent design study. This is a **target** and a migration method: the platform has not been deployed. A partial prototype exists, and its defects are [documented](02-architecture/architecture-consolidation.md).

**Reading time.** Two minutes: sections 1 and 2. Ten minutes: the whole page. Each section links to the detailed documents.

## 1. Context

An Enterprise Insurance Organization runs its reporting on an old Hadoop platform. It wants a modern, governed platform for policies, claims, risk, fraud, customer 360, regulatory reporting and partner data.

Copying the files is the easy part. The hard part is proving that the figures are still right.

| Difficulty | Why it matters |
|---|---|
| Figures feed closings, reserves and regulatory reports | A small difference must be explained, not only noticed |
| Policies live for decades | Old rules and old data must survive |
| Policies and claims are nested records | A careless flattening counts the same amount several times |
| Reinsurers, brokers and regulators use the data | A mistake is visible outside the company |

**The goal:** move to Azure Databricks one business domain at a time, without missing a closing, and with a way back at each step.

**Not known yet:** size, version and contract end date of the Hadoop platform, and number of jobs. An [inventory method](06-delivery-strategy/hadoop-migration-strategy.md) comes first.

## 2. The solution

![Platform architecture: files, APIs and PostgreSQL land in Azure storage, flow through Bronze and Silver pipelines, pass a contract gate, become Gold products in dbt and serve business users and partners, under Unity Catalog](02-architecture/diagrams/platform-architecture.png)

**In plain words.** The original data is kept untouched. Pipelines clean it and count every row: accepted, rejected or duplicate. A gate checks the result. Then business rules produce the figures used by finance, actuaries and regulators. Partners see only their own rows.

**For a technical reader**

| Part | Responsibility |
|---|---|
| Landing on ADLS Gen2 | Original bytes, kept for replay |
| Auto Loader | Picks up each new file once and loads Bronze |
| Declarative pipelines | Bronze to Silver. *Is the row right?* |
| Contract gate | Keys, counts and freshness. dbt starts only if it passes |
| dbt | Silver to Gold. *What does the row mean for the business?* |
| Unity Catalog | Roles, row filters, masks, lineage and audit |
| Delta Sharing | Read access for partners, revocable |

### How Hadoop is left behind

![Migration method: Hadoop and the new platform receive the same extract, five levels of comparison lead to a business signature, and a stable view switches users to the new data or back](02-architecture/diagrams/hadoop-migration.png)

Users connect once to a stable name. Behind it, the target changes from the old figures to the new ones after the business has signed. If something goes wrong, the name points back to the old figures. The objective is one hour. Tools that read Hadoop files directly cannot use this mechanism and move one by one.

## 3. Why these choices

### Scalability

| Choice | Why | Limit and proof needed |
|---|---|---|
| Separate compute for closings, daily jobs, analysts and partners | A heavy fraud query must not delay a regulatory report | Load test at normal volume and at 10 times the claims |
| Autoscaling, with claims first | Claims can peak suddenly after a natural disaster | The source system may be the limit, not the platform |
| Pipelines grouped by source and rhythm | One pipeline per old Hive table would be impossible to operate | Reviewed after the inventory |

**Where it stops.** Second-by-second fraud detection needs streaming and another way of working. The history load depends on the network: a hypothetical 200 TB at 1 Gbit/s takes about 18.5 days, so bandwidth is a week-one question.

Details: [scalability review](04-technical-validation/scalability-review.md)

### Robustness

| Choice | Why | Limit and proof needed |
|---|---|---|
| Both platforms fed until sign-off | The way back stays current | Costs money: two platforms at the same time |
| Five levels of comparison | Equal totals can hide opposite errors | Real client tools must be tested on the stable name (POC-6) |
| Every row counted | `received = valid + quarantined + duplicates`. Nothing disappears silently | Rejected rows need an owner |
| Signed regulatory products replicated to a second region | Proposed recovery in 8 hours; the rest is rebuilt in 48 to 72 hours | Must be tested **before** Hadoop is switched off |

Details: [reliability review](04-technical-validation/reliability-review.md), [reconciliation](06-delivery-strategy/data-reconciliation.md), [recovery](05-production-readiness/disaster-recovery.md)

### Cost

| Choice | Why | Limit and proof needed |
|---|---|---|
| Make the overlap visible | Two platforms run together. The saving starts when Hadoop servers or licences are really released, not when a table moves | Hadoop contract dates are unknown |
| Retire before migrating | An unused job costs nothing to migrate | Confirm annual uses in writing |
| Native sharing before a copy to Cloudflare R2 | A second copy pays only when partners read the same data many times | Break-even below |
| No new Microsoft Purview | Its announced support ends in November 2027 | Compare with Fabric during discovery |

**Break-even example, with hypothetical volumes and list prices read on 30 December 2026.** For 200 GB read ten times a month, R2 saves about 153 USD gross, which one day of support cancels. For 5 TB read twenty times, it saves about 7,510 USD gross and deserves a test.

Details: [FinOps review](04-technical-validation/finops-review.md)

### Optimisation

| Choice | Effect |
|---|---|
| Liquid Clustering on tables with real query patterns | Less data read, no fixed partition to maintain. Kept only if a benchmark shows a gain |
| Incremental loads | Daily work follows changed rows, not full history |
| One Silver table per repeating group | No multiplied amounts, simpler joins |
| Warehouse stops after 5 to 10 idle minutes | No payment for idle compute |

## 4. What I considered and did not choose

| Alternative | Why not here | When it is the better answer |
|---|---|---|
| Everything moved in one weekend | No practical way back, all risks on one day | A small estate with few users |
| Hadoop moved to cloud machines | Keeps the old operating model | The Hadoop contract ends too early: a temporary bridge |
| Cloud data warehouse | Spark jobs and nested data must be rewritten | About 80 % SQL and very little Spark |
| Microsoft Fabric | **Not evaluated in this study** | To compare during discovery |

Scores: [architecture alternatives](02-architecture/architecture-alternatives.md)

## 5. Possible extensions

| Extension | What it adds | Condition |
|---|---|---|
| Managed change data capture | Fresher policies and claims | The connector is generally available and the source team accepts the load |
| Streaming for fraud | Alerts before payment | A business case for one use case and an on-call team |
| Copy to Cloudflare R2 | Cheaper repeated partner reads | Measured saving above twice the total cost of the copy, for three months |
| OpenLineage | Lineage across several engines | Three or more engines outside Databricks and an audit need |
| More domain autonomy | Teams publish their own products | An active owner for each product |
| Machine learning for risk and fraud | Models on governed, versioned data | Domain signed off, and model validation in place |

## 6. Honest status

| Question | Answer |
|---|---|
| Is it running? | No. Design readiness 3.3 out of 5, operational readiness 0.7 out of 5 (self-assessed) |
| Requirements covered by the design | 70 % of 27, by [this method](04-technical-validation/requirements-traceability.md) |
| Biggest risks | Hidden users of Hadoop, unexplained regulatory differences, personal data sent to partners |
| First proofs | Deployment without stored secrets, nested amounts equal to the cent, stable name with real tools |
| Can it go to production? | **Not yet.** See the [blockers](05-production-readiness/production-blockers.md) |

## Go deeper

[High-level design](02-architecture/high-level-design.md) · [Pipelines to dbt](02-architecture/lakeflow-to-dbt-handoff.md) · [Migration waves](06-delivery-strategy/migration-waves.md) · [Security review](04-technical-validation/security-review.md) · [Decisions](03-architecture-decisions/README.md)

Product names and logos belong to their owners and are used only to identify the technologies.
