# Architecture Alternatives

## Migration style

| Criterion (weight) | Rehost Hadoop on virtual machines | Big-bang to lakehouse | Domain waves to lakehouse |
|---|---|---|---|
| Continuity (30) | 4 | 1 | 5 |
| Strategic value (20) | 1 | 5 | 4 |
| Reversibility (15) | 4 | 1 | 5 |
| Total effort (15) | 4 | 3 | 2 |
| Time to first value (10) | 2 | 1 | 4 |
| Overlap cost (10) | 4 | 4 | 2 |
| **Score out of 5** | **3.20** | **2.40** | **3.95** |

Computation: rehost 120 + 20 + 60 + 60 + 20 + 40 = 320. Big-bang 30 + 100 + 15 + 45 + 10 + 40 = 240. Waves 150 + 80 + 75 + 30 + 40 + 20 = 395. Scores are my judgement (E3), to be repeated with stakeholders.

Rehosting becomes correct if the Hadoop contract ends before waves can finish. It then serves as a bridge.

## Target platform

| Option | Strength | Weakness | Position |
|---|---|---|---|
| Azure Databricks | Spark skills and code carry over; one governance point | Vendor units; proprietary services | Selected |
| Managed Hadoop service | Fast move | Keeps the old operating model | Rejected as target |
| Cloud data warehouse | Simple SQL operation | Spark and nested data need rewriting | Better if the inventory shows more than about 80 % SQL and little Spark (E4) |
| Microsoft Fabric | Integrated Microsoft offer; now Microsoft's stated governance direction | Not evaluated in the sources | **To compare during discovery** |

The last line matters. Since Microsoft directs data governance to Fabric, a buyer with a strong Microsoft strategy will ask for that comparison. I have not performed it.

## Conversion strategies

| Strategy | Use when | Example |
|---|---|---|
| Retire | No reader for a quarterly cycle, and annual use excluded in writing | Abandoned extracts |
| Retain temporarily | Contract or regulation needs the old system | Archive query |
| Convert | Table format change only | Parquet reference table |
| Rehost code | Spark job portable with small changes | Batch aggregation |
| Refactor | Logic valuable, code unsuitable | Hive script to dbt |
| Rebuild | Business rule must change anyway | Customer 360 |
