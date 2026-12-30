# Reliability Review

## Guarantees by step

| Step | Guarantee | Mechanism |
|---|---|---|
| Landing to Bronze | Each file processed once logically | Checkpoint plus file checksum |
| Bronze to Silver | Repeatable | Business key and source sequence |
| Silver to Gold | Atomic per product version | Build, test, switch |
| Reconciliation | Repeatable on frozen inputs | Snapshot identifiers |
| Partner read | Last published version | Shared view |

Exactly-once is not claimed end to end. The goal is **effectively once**: repeated delivery does not change the result.

## Retry and isolation

| Failure | Retry | Then |
|---|---|---|
| Temporary network or quota | Three attempts, exponential delay with jitter | Alert |
| Invalid row | None | Quarantine |
| Control total mismatch | None | Stop source, call producer |
| Contract breach | None | Keep previous Gold |
| Logic error | None | Previous version, replay |

If quarantined rows exceed 1 % (E5) of a batch, or the amount exceeds a domain threshold, publication stops. This works as a circuit breaker.

## Objectives, proposed

| Asset | Recovery point | Recovery time |
|---|---|---|
| Landing and Bronze | 24 h | 24 h |
| Signed reconciliation evidence | 0 to 24 h | 48 h |
| Signed regulatory products | 24 h | 8 h, from a replicated copy already registered in the second region |
| Other Gold | Rebuilt from Bronze | 48 to 72 h |
| Analytical workspaces | Rebuilt from code | 72 h |

A daily source extract cannot give a recovery point better than the source schedule. Stronger objectives need more frequent extracts.

## Degraded service

If the target fails after cutover, the previous Gold version remains readable. If the region fails during dual run, legacy serves. **After decommissioning, that safety net disappears**, so the regional restore drill is mandatory before the last wave.
