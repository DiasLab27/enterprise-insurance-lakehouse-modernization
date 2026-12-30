# Data Reconciliation

## Five levels

| Level | Question | Example |
|---|---|---|
| 1. Inventory | Is everything there? | Files, partitions, periods |
| 2. Count and key | Same records? | Rows, distinct keys, missing keys on each side |
| 3. Control totals | Same amounts? | Premium by product and month; paid claims by movement type |
| 4. Row level | Same values? | Normalised hash by key |
| 5. Business result | Same conclusion? | Loss ratio, claims triangle, report line |

Level 2 can pass while level 3 fails. Level 3 can also pass by compensation, with +100 on one policy and −100 on another. That is why keys and totals are both compared.

## Tolerances

| Data | Proposed tolerance |
|---|---|
| Policy, claim and movement count | 0 |
| Monetary amount at native precision | 0 |
| Derived ratio | Rounding rule written in advance |
| Score of a rebuilt model | Distribution and case review, not equality |

Tolerances are approved **before** results are seen. Changing a tolerance to pass is a deviation that needs a signature.

## Classifying a difference

| Class | Meaning | Action |
|---|---|---|
| Target defect | New logic is wrong | Correct, rerun |
| Legacy defect | Old figure was wrong | Owner decides: reproduce for parity, then correct as a separate change |
| Timing | Different extraction time | Align snapshot |
| Semantic | Date, rounding or null behaviour | Document rule and approve |
| Unknown | No explanation | **Blocks cutover** |

The second class is delicate. If the old platform has been wrong for years, correcting it during migration mixes two changes and makes every difference suspicious. First reproduce, sign, then correct with a visible impact.

## Normalising before comparison

Trim strings, align encodings, set one time zone, cast decimals to the declared precision and treat null explicitly. The hash is computed after these rules, and the rules are versioned.

## Nested structures

Compare the parent count, child count by group and sum by parent. Take a policy with two vehicles and three coverages carried by the policy itself. A flat table gives six rows, but there are still three coverages. If the source prices each coverage per vehicle, six is correct. **The source grain decides**, and it is written in the contract.

## Example with fictitious figures

| Control | Legacy | Target | Difference | Class | Decision |
|---|---|---|---|---|---|
| Policies in force | 10,000 | 10,000 | 0 | None | Accept |
| Coverages | 24,300 | 24,300 | 0 | None | Accept |
| Annual premium | 5,120,400.00 | 5,120,412.50 | 12.50 | Semantic: rounding by coverage instead of by policy | Refused until finance chooses the rule |

The amount is small, but the cause affects every policy. **Materiality is judged on the cause, not only on the amount.**

## Evidence

Snapshot identifiers, rule version, totals, explanation, approver and date are kept in an immutable store beyond the life of Hadoop.
