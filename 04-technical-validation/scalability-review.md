# Scalability Review

## Load drivers

| Driver | Behaviour |
|---|---|
| Policies in force | Slow growth, high renewal peak |
| Claims | Sudden peak after a catastrophe |
| History | One-time load, larger than any daily load |
| Closing calendar | Many products needed on the same days |
| Partners | Grows by contract and by read frequency |

## Sizing model

`daily compute hours = (changed rows + impacted rows) / measured throughput × safety factor`

`history load days = total compressed volume / (copy rate × daily window)`

Illustration with **hypothetical** values (E4): 200 TB copied at an effective 1 Gbit/s, 24 hours a day, needs about 200 × 8 × 1,000 / 1 / 86,400 = 18.5 days. If the line gives only 8 hours, it is about 56 days. This simple calculation decides between network copy and a physical appliance, so the bandwidth question comes in week one.

## Scenarios

| Load | Effect | Response | Limit |
|---|---|---|---|
| Nominal | Daily batch | Job compute per domain | Not measured |
| x10 claims in one week | Bronze and Silver backlog | Autoscaling; aggregates later; priority to claims | Source extraction capacity |
| x10 history | Longer copy | Appliance; split by period | Calendar |
| x100 partner reads | Egress and warehouse queue | R2 break-even; materialised extracts | Contract terms |
| x100 events | Batch unsuitable | Streaming for one use case | New operating model |

## Workload isolation

Closing jobs, daily pipelines, interactive analysis and partner reads use separate compute. A heavy fraud query must not delay a regulatory report.

## Known limits

The documentation gives 1,000 concurrent pipeline updates per workspace and 1,000 datasets per pipeline. These are far above the hypothetical estate, but one pipeline per Hive table would waste them. Group tables by source and rhythm.

## Acceptance

Run 1x and 10x claims loads on synthetic data. Publish duration at median and p95, plus cost. Until then, scalability is a design property and not a result.
