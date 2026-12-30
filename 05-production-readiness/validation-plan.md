# Validation Plan

| Proof type | Claims |
|---|---|
| Shown by sources | Domains, target layers, sharing need, delivery tools |
| Coherent by design | Contract, idempotency, stable name, waves |
| Supported by documentation | Sharing, clustering, federation, connector prerequisites |
| Needs a proof of concept | [POC-1 to POC-6](../04-technical-validation/integration-validation.md) |
| Needs a load test | Claims peak, history load, legacy comparison |
| Needs security validation | Access matrix, share isolation, penetration test |
| Needs operational validation | Cutover, rollback, restore, closing by operations |

## Sequence

| Order | Activity | Exit criterion | Blocks |
|---|---|---|---|
| 1 | Inventory from metadata and logs | 95 % of reads mapped to an owner | Wave plan |
| 2 | Region and outsourcing review | Signed | Real data |
| 3 | POC-1 | No stored secret | Foundation |
| 4 | POC-4 on synthetic nested data | Equal sums | Pilot |
| 5 | Access matrix; POC-6 on the stable name | All cells as designed; each tool type switches and returns | Real data; pilot cutover |
| 6 | Pilot load and five reconciliation levels | Signed parity | Pilot cutover |
| 7 | Cutover and rollback rehearsal | Under one hour | Pilot cutover |
| 8 | Performance comparison | Inside current window | Each critical wave |
| 9 | Penetration test and share isolation | No high finding | External sharing |
| 10 | Parallel closings | Two signed | Regulatory cutover |
| 11 | Regional restore | Objectives met | Decommissioning |

## Synthetic data set

It must contain a policy with two vehicles, coverages carried by one vehicle and coverages carried by the policy, a mid-term change, a cancelled renewal, a claim reopened after closure, a negative recovery, a late payment, a duplicate file, an unknown currency and a missing policy key. These cases break migrations more often than volume does.

## Operational acceptance

Operations run one closing, one incident and one rollback using the runbooks, without the migration team.
