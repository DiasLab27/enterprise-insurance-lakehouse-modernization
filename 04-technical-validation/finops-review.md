# FinOps Review

Volumes are hypothetical. Published prices were read on 30 December 2026 and must be checked again. Databricks prices are left as variables because I could not confirm them from an official page.

## Cost model

`run cost = Σ compute hours × rate + storage + network + security and logging + support`

`migration cost = delivery effort + target run cost during overlap + legacy cost beyond its planned end + one-time copy`

Legacy cost before its planned end would be paid anyway. Counting it as migration cost would exaggerate the case against migrating.

`net saving starts = when legacy capacity is really released, not when a table is migrated`

## Overlap is the cost people forget

Let `L` be the legacy monthly cost and `T` the target monthly cost when complete. With a fixed-cost cluster, legacy stays at `L` until capacity is removed. If waves last 18 months and the target grows linearly, extra spend during migration is about `18 × T / 2 = 9 T`, without any saving on `L`. If the cluster can shrink by wave, saving begins earlier. **The licence and hardware contract therefore influence the order of waves.**

## Three scenarios

| | MVP, one domain | Nominal, seven domains | High scale |
|---|---|---|---|
| Storage | Small, copy of one domain | All history plus versions | Same with retention tiers |
| Compute | Job plus small warehouse | Isolated by domain | Reserved commitment to evaluate |
| Network | One-time copy | Partner reads | R2 or other distribution may be justified |
| Main cost | People | Overlap | Compute and partner reads |
| Monthly formula | `S₁s + H₁r` | `S₂s + H₂r + G₂e + L` | `S₃s + H₃r(1-d) + min(G₃e, R2 copy)` |
| Annual | 12 × monthly | 12 × monthly, less released `L` | 12 × monthly |

`S` storage in GB, `s` storage price, `H` compute hours, `r` rate, `G` external GB read, `e` egress price, `d` negotiated discount.

## Partner distribution break-even

`monthly saving = e × (G − C) − storage on R2 − clone compute − operations`

`G` = GB read externally, `C` = changed GB copied to R2.

Azure internet egress, North America and Europe list prices in USD: 0.087 per GB in the first paid tier, 0.083 in the next and 0.07 above 50 TB. R2 storage is 0.0185 per GB-month from 1 January 2027 for new customers, and from 15 March 2027 for existing pay-as-you-go customers. Free allowances and R2 request charges are ignored here.

| Case | Read | Native egress | R2 storage and copy | Gross saving |
|---|---|---|---|---|
| A: 200 GB, ten full reads, all refreshed | 2,000 GB | 2,000 × 0.087 = 174 | 200 × 0.0185 + 200 × 0.087 = 21 | 153 per month |
| B: 5 TB, twenty full reads, 20 % changed | 100 TB | 870 + 3,320 + 3,500 = 7,690 | 92.5 + 87 = 180 | 7,510 per month |

Sharing a view may also use provider compute or a temporary materialisation. That cost is not in the table and must be measured during the access test.

In case A, one day of support each month removes the saving. In case B, R2 is worth a proof of concept. The answer depends on **repeated external reads**, not on table size.

## Guardrails

| Guardrail | Value (E5) |
|---|---|
| Mandatory tags | Domain, product, environment, wave |
| Warehouse auto-stop | 5 to 10 minutes, tested |
| Budget alerts | 50, 80 and 100 % |
| Maximum job duration | Three times median |
| Overlap report | Monthly, by wave, visible to sponsor |

## Hidden costs

Regional standby (replica storage, minimal workspace and warehouse), legacy export after each batch, business time for reconciliation, legacy specialists retained, dual support, retraining, legal review and archive access after closure.

## If the budget is cut by half

Retire more, migrate policies, claims and regulatory data only, use one environment pair instead of three, and defer fraud and customer 360. Do not cut reconciliation or the rollback drill.
