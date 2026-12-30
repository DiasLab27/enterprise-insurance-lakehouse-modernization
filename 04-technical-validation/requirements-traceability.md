# Requirements Traceability

Coverage is at **design level**. Evidence codes are in [assumptions](../10-references/assumptions.md).

| ID | Requirement | Origin | Priority | Component | Mechanism | Business value | Coverage | Evidence | Remaining gap | Acceptance criterion | Validation |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-001 | Hive tables and history | Explicit | Mandatory | Migration waves | Copy, convert, reconcile | History kept | Partially | E2, E3 | No inventory | All in-scope tables have a decision and signed parity | Pilot |
| FR-002 | Spark workloads | Explicit | Mandatory | Pipelines, jobs | Classify then convert | Logic kept | Partially | E3 | Code not seen | Each job retired, converted or retained with owner | Pilot |
| FR-003 | Domain products | Explicit | Mandatory | dbt Gold | One project per domain | Shared definitions | Fully | E1, E3 | Definitions to approve | Owner approves definition and figures | Acceptance |
| FR-004 | Regulatory reporting | Explicit | Mandatory | Last wave, bitemporal data | Dual run over two closings | Continuity | Partially | E3 | Report list unknown | Two closings with no unexplained gap | Parallel close |
| FR-005 | Partner sharing | Explicit | High | Delta Sharing | View per recipient | Fewer extracts | Fully | E2, E3 | Partner technology | Partner reads only its rows; revocation works | Access test |
| FR-006 | Nested structures | Explicit | High | Silver model | One table per repeating group | Correct amounts | Fully | E3 | Real schemas | Sum before equals sum after | POC-4 |
| FR-007 | Four ingestion modes | Explicit | High | Auto Loader, connector, API extract, optional streaming | Same Bronze contract | Reuse | Partially | E2, E3 | Connector in preview | Replay changes nothing | POC-2 |
| MIG-001 | Coexistence | Explicit | Mandatory | Dual feed, stable names | Both platforms fed from sources | Continuity | Partially | E3 | Source capacity for two extracts; legacy export and client tools untested | Both products current for each wave | Pilot |
| MIG-002 | Reconciliation | Explicit | Mandatory | Reconciliation service | Five comparison levels | Trust | Fully | E3 | Tolerances | Zero unexplained difference | Pilot |
| MIG-003 | Cutover and rollback | Explicit | Mandatory | Stable consumer name | Repoint | Reversibility | Partially | E3 | Mechanism untested; tools that read HDFS or HiveServer2 directly are not covered | Rollback in one hour | POC-6, drill |
| MIG-004 | Decommissioning | Explicit | High | Runbook | Read audit, archive, erase | Savings | Partially | E3 | Contract and retention rules | No read for a full cycle, signed closure | Audit |
| GOV-001 | Lineage | Explicit | High | Unity Catalog | Native plus external objects | Audit | Fully | E2 | Legacy lineage manual | Gold column traced to source file | Trace test |
| GOV-002 | Personal-data discovery | Explicit | High | Contracts, tags | Declared classes, reviewed | Protection | Partially | E3 | Automatic classification documented, not tested on this data | No unclassified column in Silver | Scan test |
| GOV-003 | Contracts and quality | Explicit | High | Expectations, dbt, quarantine | Severity model | Reliable figures | Fully | E2, E3 | Thresholds | Received equals valid plus rejected plus duplicates | Fault injection |
| GOV-004 | Domain ownership | Explicit | Medium | Operating model | Federated roles | Accountability | Partially | E3 | People not named | Each product has owner and steward | Review |
| SEC-001 | Fine-grained access | Explicit | Mandatory | Unity Catalog | Filters and masks by group | Confidentiality | Fully | E2, E3 | Access matrix | Matrix passes for each role | Access test |
| SEC-002 | No stored secrets | Explicit | High | Federated identity | Short-lived tokens | Smaller attack surface | Fully | E2 | Prototype does not comply | No secret variable in delivery | POC-1 |
| SEC-003 | Isolation | Explicit | High | Catalogs, storage, workspaces | Binding and separate identities | Contained errors | Fully | E3 | Shared regional metastore | Dev identity cannot read production | Negative test |
| SEC-004 | Third-party resilience | Inferred | Mandatory if regulated | Register, exit plan | Provider record and exit test | Compliance | Partially | E2, E3 | Legal review | Register complete, exit test run | Audit |
| NFR-001 | Performance parity | Inferred | High | Clustering, warehouses | Benchmark against legacy | Acceptance | Insufficient evidence | E6 | No baseline | Critical workloads within agreed window | Benchmark |
| NFR-002 | Scalability | Explicit | High | Elastic compute | Incremental by batch | Growth | Partially | E3 | Volumes | 10x claims load within window | Load test |
| NFR-003 | Recovery | Inferred | High | Paired copy, code rebuild | Restore order | Resilience | Partially | E3 | Not drilled | Objectives met | Drill |
| OPS-001 | Infrastructure as code | Explicit | High | Terraform | State per environment | Repeatability | Fully | E1, E3 | Not proven by run | Test environment rebuilt | Rebuild |
| OPS-002 | Gated delivery | Explicit | High | Azure DevOps, bundles | Tests and approval | Safe change | Fully | E1, E3 | Gates to correct | Contract breach blocks merge | Negative test |
| OPS-003 | Monitoring and handover | Explicit | High | Alerts, runbooks | Indicators per product | Stable run | Partially | E3 | Team unknown | Operations run one closing alone | Handover test |
| FIN-001 | Cost control | Explicit | High | Tags, budgets, overlap plan | Cost per product | Sponsor trust | Partially | E2, E3 | Prices and volumes | Spend within 10 % of plan | Monthly review |
| BUS-001 | Continuity | Explicit | Mandatory | Waves and freeze calendar | No cutover near closing | No disruption | Fully | E3 | Calendar | No missed deadline | Post-wave review |

## Coverage calculation

Fully counts 1, partially 0.5, insufficient evidence 0. All requirements are in the denominator.

| Status | Count | Points |
|---|---|---|
| Fully | 12 | 12.0 |
| Partially | 14 | 7.0 |
| Insufficient evidence | 1 | 0.0 |
| **Total** | **27** | **19.0, that is 70 %** |

Verified operational coverage: **0 %**.
