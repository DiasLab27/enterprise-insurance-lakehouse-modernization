# Executive Summary

**Situation.** Insurance analytics run on Hadoop. The organisation wants a governed lakehouse for seven domains and safer partner sharing.

**Main difficulty.** The risk is not copying data. It is changing a figure used in a closing, reserve or regulatory report without being able to explain it.

**Proposal.** Migrate one business domain at a time to Azure Databricks. Feed both platforms from the sources. Compare results at five levels. Switch consumers only after the business owner signs. Keep a one-hour return path during an agreed window.

**What makes it credible**

- Regulatory reporting moves last and runs in parallel for two closings.
- Overlap cost is shown from the start and ends on an agreed date.
- Products with an announced end of support are not introduced.
- Defects found in the author's earlier prototype are published and corrected.

**What is unknown.** Size, versions, number of jobs, contract end date and region. The first 45 person-days answer these questions.

**Status.** Design readiness 3.3 out of 5. Operational readiness 0.7 out of 5. Production decision: No-Go until eight blockers close.

**Decision requested.** Fund discovery, foundation and one policy pilot: about 215 person-days of direct effort, or 700 to 1,000 of funded team capacity, under stated assumptions. Decide on the remaining waves with measured unit costs.
