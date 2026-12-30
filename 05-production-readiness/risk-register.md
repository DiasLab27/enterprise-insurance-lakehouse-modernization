# Risk Register

| ID | Risk | Level | Probability | Impact | Mitigation | Proposed owner | Residual |
|---|---|---|---|---|---|---|---|
| R-01 | Hidden consumers or jobs appear after cutover | Critical | High | High | Access log study over one quarterly closing, signed list of annual processes, interviews, stable names | Migration lead | Medium |
| R-02 | A regulatory or reserve figure changes without explanation | Critical | Medium | Very high | Last wave, two closings, signed differences | Finance and actuarial | Medium |
| R-03 | Personal data leaves through a share or a careless copy | Critical | Medium | Very high | Share review, restricted copy zone, rebuilt access | Security | Medium |
| R-04 | Rollback fails because legacy is no longer current | Critical | Medium | High | Dual feed and monitored export until window closes, rehearsal | Platform lead | Medium |
| R-05 | Hadoop contract ends before the last wave | High | Medium | High | Date known in week one, rehost option | Sponsor | Medium |
| R-06 | Overlap continues without end | High | High | Medium | End date and owner by wave, monthly report | Sponsor | Medium |
| R-07 | Legacy experts leave | High | Medium | High | Early knowledge capture, retention plan | HR and migration lead | Medium |
| R-08 | Change capture harms the core system | High | Low | Very high | Snapshot first, bounded log | Source owner | Medium |
| R-09 | Region or provider does not satisfy outsourcing rules | High | Medium | High | Legal review before real data | Compliance | Low |
| R-10 | Unnesting multiplies amounts | High | Medium | High | Sums before and after, grain rules | Data architect | Low |
| R-11 | A preview feature changes | Medium | Medium | Medium | Not on the critical path | Platform lead | Low |
| R-12 | The same rule exists in two tools | Medium | Medium | Medium | Rule register, review | Data architect | Low |
| R-13 | Incremental Gold drifts | Medium | Medium | Medium | Monthly full comparison | Domain engineer | Low |
| R-14 | Partner token is misused | Medium | Low | High | Federation, IP list, 90 days | Security | Medium |
| R-15 | Clustering keys are poor | Low | Medium | Low | Quarterly review | Platform | Low |

4 critical, 6 high, 4 medium and 1 low. Residual levels assume the mitigation works; none has been tested. No critical risk can reach Low before its control has been tested.
