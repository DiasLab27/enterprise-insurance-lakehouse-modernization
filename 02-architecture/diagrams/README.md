# Diagram Index

## Overview diagrams (PNG)

| Diagram | File |
|---|---|
| Complete platform | [platform-architecture.png](platform-architecture.png) |
| Leaving Hadoop: comparison, signature, switch | [hadoop-migration.png](hadoop-migration.png) |

They are explained on the [architecture page](../../ARCHITECTURE.md). Both show a target that has not been deployed.

## Detailed diagrams (Mermaid)

Diagrams are kept next to the text that explains them.

| Diagram | Type | State shown | Location |
|---|---|---|---|
| Insurance lakehouse and neighbours | C4 context | Target with legacy | [Overview](../architecture-overview.md) |
| Platform containers | C4 container | Target | [High-level design](../high-level-design.md) |
| Coexistence | Migration | Temporary | [High-level design](../high-level-design.md) |
| Trust boundaries | Security | Target with legacy | [High-level design](../high-level-design.md) |
| Deployment | Deployment | Target | [High-level design](../high-level-design.md) |
| Failure and recovery | Flow | Target | [High-level design](../high-level-design.md) |
| Policy and claim model | Entity | Target Silver | [Low-level design](../low-level-design.md) |
| Batch handoff | Sequence | Target | [Handoff](../lakeflow-to-dbt-handoff.md) |
| Claim movement and cutover | Sequence | Coexistence | [Data flow](../end-to-end-data-flow.md) |
| Wave dependency | Migration | Plan | [Waves](../../06-delivery-strategy/migration-waves.md) |
| Decision for each workload | Decision | Method | [Migration strategy](../../06-delivery-strategy/hadoop-migration-strategy.md) |
| Delivery pipeline | Flow | Target | [Operations](../../04-technical-validation/operational-excellence.md) |

The two overview diagrams keep the visual style of the original diagrams, but show the reviewed target. Their differences are described in the [consolidation](../architecture-consolidation.md).

## Component view: reconciliation service

```mermaid
flowchart LR
  L[(Legacy snapshot)] --> N[Normalise values<br/>versioned rules]
  T[(Gold snapshot)] --> N
  N --> K[Compare keys]
  N --> A[Compare totals]
  K --> D[Row detail<br/>only where needed]
  A --> D
  D --> C{Classify cause}
  C -- known --> S[Owner signs]
  C -- unknown --> X[Cutover blocked]
  S --> E[(Immutable evidence)]
  X --> E
```
