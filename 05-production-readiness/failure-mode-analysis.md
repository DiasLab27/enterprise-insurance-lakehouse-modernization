# Failure Mode Analysis

Theoretical stress test. Nothing was executed. "Existing" means present in the earlier designs; "added" means proposed by this review.

| # | Scenario | Affected | Expected behaviour | Existing | Added | Test and success criterion | Residual |
|---|---|---|---|---|---|---|---|
| 1 | Catastrophe multiplies claims by ten | Ingestion, claims Gold | Backlog, claims first | Autoscaling | Priority and isolated compute | Load x10; deadline met | Medium |
| 2 | Source unavailable at closing | Source domain | Previous product kept and dated | None explicit | Freshness label, manual extract | Block source; no partial publish | Medium |
| 3 | Same file delivered twice | Silver | No change | Partial and faulty (F-02) | Key and sequence | Replay; equal checksum | Low |
| 4 | Correction arrives after the first version | Silver | New version stored | Faulty (F-01) | Ordered merge | Send v1, v3, v2; v3 current | Low |
| 5 | Column renamed | Bronze, Silver | Pipeline stops for source | Schema evolution | Contract gate | Rename in test; no silent null | Low |
| 6 | Bad rows peak | Publication | Quarantine and stop | Partial, at ingestion only (F-03) | Threshold | Inject 2 %; no publication | Low |
| 7 | Gold fails halfway | One domain | Current version stays | None explicit | Build beside, switch | Kill model; consumers unaffected | Low |
| 8 | Wrong figure found after cutover | Consumers | Return to legacy | None | Stable name, dual feed | Rollback in one hour | Medium |
| 9 | Hidden job still writes to legacy | Reconciliation | Difference appears | None | Write audit, freeze | Detect planted job | Medium |
| 10 | Change log fills source disk | Core policy system | Slot dropped at limit | None | Alert, finite limit | Pause consumer; source healthy | Low |
| 11 | Delivery credential expires | Delivery | Release blocked; data runs | Federation planned | Emergency procedure | Revoke in test | Low |
| 12 | Partner token stolen | Partner data | Access stopped | Expiry | IP list, federation | Revoke; blocked in one hour | Medium |
| 13 | Region lost during dual run | Target | Legacy serves | Storage copy | Order of rebuild | Tabletop, then drill | Medium |
| 14 | Region lost after closure | All | Restore from paired copy | Same | Drill before last wave | Meet objectives | Medium |
| 15 | Budget exceeded | Compute | Non-critical work paused | None explicit | Tags, alerts, order of cuts | Simulated alert | Low |
| 16 | Erasure request | All copies | Data removed or legal hold recorded | None explicit | Copy register including shares | Synthetic person absent | Medium |
| 17 | Fraud model gives biased or false alert | Customers | Human reviews | None explicit | Score is advice, version stored | Review sample | Medium |
| 18 | Platform vendor must change | Platform | Tables exported, code rewritten | Delta | Exit test, dbt SQL | Read tables with another engine | Medium |

Agent and language-model failures are not included because the target contains no such component.
