# Hadoop Migration Strategy

This dossier covers fifteen steps. The source documents contain **no inventory**, so the method is concrete and the figures are missing on purpose.

## 1. Current state

| Known | To discover |
|---|---|
| Hadoop with Hive and Spark | Distribution, versions, support end date |
| Batch-oriented | Schedules, window, failures |
| Several insurance domains | Volume, tables, jobs, users by domain |
| Regulatory and partner uses | Reports, recipients, calendar |

## 2. Workload inventory

| Evidence source | What it gives |
|---|---|
| Hive metastore | Tables, formats, partitions, owners, functions |
| File system image | Size, file count, last access, permissions |
| Scheduler definitions | Jobs, order, frequency |
| Query and audit logs | Real readers and writers |
| Code repositories | Logic, custom functions |
| Interviews | Manual steps, meaning, deadlines |

Observe logs over at least one **quarterly** closing. Annual processes will not appear, so business owners confirm them in a signed list. Nothing is erased until one annual closing has passed, or until the owners sign a waiver.

## 3. Dependency mapping

Build a graph of source, job, table, report and person. Mark shared tables: they set the order of waves. An unowned dependency is a risk, not a detail.

## 4. Classification

```mermaid
flowchart TD
  A[Workload] --> B{Read in a quarterly cycle<br/>or listed as annual?}
  B -- no --> C{Legal retention?}
  C -- no --> R1[Retire]
  C -- yes --> R2[Archive with query access]
  B -- yes --> D{Business rule<br/>still correct?}
  D -- no --> R3[Rebuild with owner]
  D -- yes --> E{Code portable?}
  E -- mostly --> R4[Convert]
  E -- no --> R5[Refactor]
```

| Complexity | Signs | Unit effort, hypothesis |
|---|---|---|
| Simple | Standard SQL, one source, supported format | 1 to 2 days |
| Medium | Several joins, partition logic, nested fields | 3 to 6 days |
| Complex | Custom functions, custom formats, cross-domain, regulatory | 8 to 20 days |

Units include reconciliation, which is often as long as conversion.

## 5. Target architecture

See the [high-level design](../02-architecture/high-level-design.md).

## 6. Waves

See [migration waves](migration-waves.md).

## 7. Pilot

Policies: useful, understandable, shared by other domains, and not directly a regulatory submission. It contains nested structures, so it tests the hard modelling problem early.

## 8. Data movement

| Step | Choice | Point to check |
|---|---|---|
| History copy | Physical appliance or distributed copy, by bandwidth | Checksums, encryption, small files |
| Permissions | Rebuilt from roles | Do not copy broad legacy access |
| Table conversion | Convert, clone or rewrite | In-place conversion does not fix small files |
| Unsupported formats | Rewrite | Custom serialisers |
| Hive functions | Rewrite and test with examples | Dates, null handling, decimal rounding |
| New data | Feed both platforms from the source | Source extraction load |

**Semantic traps:** Hive and current Spark can treat dates, casts, null ordering and decimal precision differently. Each is a reconciliation test, not a footnote.

## 9. Coexistence

Metastore federation can expose Hive metadata in Unity Catalog. For an external metastore it is read-only, supports only certain versions, and needs storage the platform can read. I found no confirmation for tables still on HDFS, so data is copied first. It is a **bridge**, never the target.

Tools from the vendor's labs may help with assessment and SQL conversion. Their Hive coverage must be checked, and automatically converted code is reviewed like any other code.

## 10. Reconciliation and 11. Performance

See [data reconciliation](data-reconciliation.md) and the [comparison protocol](../04-technical-validation/performance-review.md).

## 12. Dual run

| Rule | Reason |
|---|---|
| Same extract to both platforms | Differences come from logic, not timing |
| Same reference data version | Same |
| Code freeze on legacy for the domain | Moving targets never reconcile |
| Minimum one month, one closing for finance-related products | Calendar effects |
| End date agreed at start | Limits overlap |

## 13. Cutover and rollback

| Step | Action | Decision owner |
|---|---|---|
| D-10 | Checklist, notice, calendar check | Wave board |
| D-1 | Final reconciliation | Business owner |
| Before D-10 | Consumers already read the stable name, still served by the legacy snapshot | Migration lead |
| D | Repoint stable name to Gold, verify reads | Platform |
| D+1 to D+30 | Legacy stays fed; daily comparison | Migration lead |
| Trigger | Material difference, missed deadline, access failure | Business owner |
| Rollback | Repoint to the latest legacy snapshot, state its age, log impact, reopen | Platform |
| Point of no return | Legacy feed stops after signature | Sponsor |

Data written by consumers to the target after cutover needs a return plan. Products are read-only for this reason.

## 14. Decommissioning and cost

1. Block writes, then reads, for one quarterly cycle, and keep data until the annual condition in step 2 is met. Watch for errors.
2. Archive records with legal retention in an open format with their schema.
3. Test that an archived year can be read.
4. Revoke accounts, keys and network paths.
5. Erase disks and obtain evidence.
6. Reduce nodes or licences. **Only now is the saving real.**

## 15. Handover

See [operational excellence](../04-technical-validation/operational-excellence.md).
