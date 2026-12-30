# Disaster Recovery

## Three periods, three strategies

| Period | Recovery site | Main weakness |
|---|---|---|
| Before cutover | Legacy still serves | None for consumers |
| Dual run after cutover | Repoint to legacy | Works only if legacy is current |
| After decommissioning | Paired region and code | Must be proven before closure |

## Protection by asset

| Asset | Protection | Order of restore |
|---|---|---|
| Code, Terraform state, contracts | Repository plus protected state copy | 1 |
| Identity, network, keys | Rebuilt from code; key recovery enabled | 2 |
| Landing and Bronze | Daily copy to paired region | 3 |
| Signed regulatory Gold tables | Replicated after each signature and registered in the metastore of the second region | 3, before any rebuild |
| Reconciliation and sign-off evidence | Immutable copy | 4 |
| Silver | Rebuilt from Bronze | 5 |
| Other Gold | Rebuilt by priority: claims, then others | 6 |
| Partner shares | Recreated; partners receive new profiles if needed | 7 |

**Two speeds.** Signed regulatory products are served in 8 hours from their replica, with a small workspace and warehouse kept ready in the second region. They do not wait for Bronze. Everything else is rebuilt in 48 to 72 hours. Computing a **new** closing in the second region needs the slower path, and the business must accept that.

Managed tables cannot be recovered by copying files alone: the metastore belongs to a region. The recovery region needs its own metastore, permissions from code and tables registered or cloned there. This is the step most plans omit.

## Backup against error, not only disaster

Delta history helps with recent mistakes, but it is not a backup. A deleted table, a compromised account or an expired retention needs an independent copy with different administrators.

## Drill

1. Restore one domain in the second region using code only.
2. Compare it with signed reconciliation totals.
3. Measure actual time and data loss.
4. Record every manual action, then remove it.

**Success:** signed regulatory product served in 8 hours or less from its replica, one domain rebuilt in 72 hours or less, difference with signed totals equal to zero, no undocumented action. Objectives are proposals in the [reliability review](../04-technical-validation/reliability-review.md).
