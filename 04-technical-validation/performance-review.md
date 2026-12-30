# Performance Review and Comparison Protocol

No baseline exists. No improvement is claimed.

## Why a fair comparison is difficult

| Bias | Correction |
|---|---|
| Legacy cluster is shared | Measure at the same business hour over ten runs |
| Target is empty | Test with concurrent load |
| Migrated query was also simplified | Report rewrite and platform effects separately |
| Cache | Record first and repeated runs |
| Different data volumes | Compare on the same frozen snapshot |

## Protocol

1. Select ten workloads: three critical, four frequent and three heavy.
2. Record legacy duration at median and p95, input volume, output rows and failures.
3. Run on the target with the same snapshot and check that results are equal.
4. Record duration, compute size and cost.
5. Accept, tune or document a reasoned exception.

A fast result that is wrong is a failure. Reconciliation comes before speed.

## Probable bottlenecks

| Symptom | Likely cause | First action |
|---|---|---|
| Long history load | Millions of small files | Compact during copy |
| Slow policy lookup | Layout by date only | Cluster by policy key and date |
| Claims model slows monthly | Full rebuild | Incremental merge with monthly full check |
| Skewed task | Large group contract | Isolate large keys |
| Slow start | Cold cluster | Serverless warehouse or job pool, compare cost |

## Proposed acceptance

Critical workloads finish within the current business window at p95. The target does not have to beat legacy on every query. It must never miss a deadline.
