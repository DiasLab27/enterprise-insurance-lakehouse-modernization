# From MVP to Enterprise

## Minimum viable architecture

| Included | Excluded for now |
|---|---|
| One region, development, test and production | Second active region |
| Policies with one year plus one old closed year | Full history |
| File extract, Auto Loader | Change capture and streaming |
| Bronze, Silver, quarantine, one dbt project | Seven domain projects |
| Reconciliation service, levels 1 to 5 | Automated statistical anomaly detection |
| Unity Catalog roles and masks | External sharing |
| Stable consumer names, rollback | R2, Marquez, Purview |

Why one old closed year? It contains old product codes and past rules. A pilot on recent data only gives false confidence.

## Hypotheses to test

| Hypothesis | Test | If false |
|---|---|---|
| Nested policies unnest without amount error | POC-4 | Change grain |
| The owner can sign within two weeks | Real pilot | Reduce scope or increase business time |
| Rollback takes less than one hour | Rehearsal | Redesign consumer access |
| Unit effort is realistic | Compare estimate with actual | Recalculate all waves |

## Growth

| Step | Trigger | Addition |
|---|---|---|
| Second domain | Pilot signed | Domain template |
| Managed change capture | Need under one day, POC-2 passed | Connector |
| Streaming | Fraud decision proven useful in minutes | Event path for one case |
| R2 distribution | Break-even for three months | Replica and controls |
| Cross-engine lineage | Three external engines and audit need | OpenLineage service |
| Domain autonomy | Maturity level 3 | Independent release |

## Value measured at pilot

Time to answer a policy question, manual controls removed, failures by month and accepted definitions. Values start from a measured baseline, which does not exist yet.
