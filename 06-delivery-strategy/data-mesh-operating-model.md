# Data Mesh Operating Model

## What is adopted

| Principle | Application | Limit |
|---|---|---|
| Domain ownership | A business owner signs definition and quality | After the wave is stable |
| Data as a product | Contract, documentation, service level | Only for shared products |
| Self-service platform | Templates for pipeline, dbt, contract, monitoring | Platform team maintains few templates |
| Federated governance | Global rules set together, enforced by platform | Domains cannot weaken them |

## Decision rights

| Decision | Domain | Platform | Data council | Security and compliance |
|---|---|---|---|---|
| Meaning of "earned premium" | Decides | Informed | Consulted | Informed |
| Shared definition of customer | Proposes | Informed | Decides | Consulted |
| Table layout | Consulted | Decides | Informed | Informed |
| Access to personal data | Requests | Applies | Informed | Decides with owner |
| Breaking contract change | Proposes | Checks impact | Arbitrates | Informed |
| New technology | Requests | Decides through ADR | Informed | Consulted |

## Product contract content

Owner, purpose, grain, keys, columns with class, definitions, freshness, quality thresholds, consumers, version, retirement notice and support contact.

## Domain maturity

| Level | Domain can | Entry condition |
|---|---|---|
| 1. Assisted | Sign definitions | Owner named |
| 2. Co-owner | Change dbt with review | One analytics engineer trained |
| 3. Autonomous | Release alone within guardrails | Three months without a contract breach |

## When not to use it

With two or three data engineers in total, federated delivery only divides scarce skills. Keep business ownership and centralise engineering.

## Failure signals

Two products give different "active customers". Owners approve without looking. The platform team writes all domain SQL one year after the wave. Each signal is reviewed quarterly.
