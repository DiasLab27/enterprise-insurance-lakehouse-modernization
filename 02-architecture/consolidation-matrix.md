# Consolidation Matrix

| Component or decision | Source | Requirement | Purpose | Advantage | Limitation | Compatibility | Ops | Cost | Security | Scalability | Decision | Rationale | Validation |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Azure Databricks | I1 to I3 | FR-002, NFR-002 | Processing platform | Spark continuity from Hadoop | Vendor dependency | High | Medium | Consumption | Strong | High | KEEP | ADR-001 | Pilot |
| ADLS Gen2 | All | FR-001 | Storage | Directory permissions, private access | Single region by default | High | Low | Low | Strong | High | KEEP | Natural HDFS successor | Restore test |
| Delta Lake | All | FR-001 | Table format | ACID, history | Conversion needed | High | Low | Low | Neutral | High | KEEP | | Parity test |
| Auto Loader | I1, I2 | FR-007 | Incremental files | Mature and simple | Files only | High | Low | Low | Neutral | High | KEEP | First ingestion path | None |
| Lakeflow Connect | I1, I2 | FR-007 | Managed change capture | Less code | PostgreSQL in public preview; continuous gateway | Conditional | Medium | Continuous compute | Source rights | Adequate | REQUIRES VALIDATION | ADR-006 | POC-2 |
| Kafka ingestion | I1 | FR-007 | Event streams | Low latency | Needs a use case | High | Medium | Always on | Broker access | High | OPTIONAL | Fraud only if latency is proven useful | Business case |
| Declarative pipelines | I1 to I3 | FR-006, GOV-003 | Bronze and Silver | Dependencies and expectations | Some operations restricted | High | Low | Compute | Unity Catalog | High | KEEP | ADR-003 | None |
| dbt | I1 to I3 | FR-003 | Gold business logic | Tests, review, documentation | Another tool | High | Low | Warehouse | Schema scope | Warehouse | KEEP | ADR-003 | None |
| Unity Catalog | All | SEC-001, GOV-001 | Access, lineage, discovery | In the query path | Lineage stops at metastore | High | Low | Included | Strong | High | KEEP | ADR-004 | Access matrix |
| Microsoft Purview governance | I1 to I3, P1 | GOV-002 | Enterprise catalogue | Broad scanning | New accounts closed; support ends 12 Nov 2027 | Expiring | Medium | Medium | Neutral | n/a | REMOVE | ADR-004 | Classification test |
| OpenLineage and Marquez | I1, I3 | GOV-001 | Cross-tool lineage | Open standard | Extra service; overlap | Partial | High | Medium | Extra surface | Medium | DEFER | ADR-005 | External lineage test |
| Great Expectations | I1 to I3 | GOV-003 | Validation | Expressive | Third rule engine | High | Medium | Low | Neutral | Medium | REPLACE | Pipeline expectations and dbt tests, ADR-007 | Fault injection |
| Quarantine | I1 to I3 | GOV-003 | Isolate rejects | Auditable | Partial in the prototype: text fields at ingestion only | High | Low | Low | Same as source | High | KEEP | Corrected, F-03 | Count test |
| Data contracts | P1, I1 | GOV-003 | Producer obligations | Early failure | Negotiation | High | Low | Low | Carries class | High | KEEP | | Contract test |
| Liquid Clustering | I1, I2 | NFR-001 | Data layout | Adaptable keys | Conflict with R2 sharing | Conditional | Low | Maintenance | Neutral | High | KEEP | ADR-009 | Benchmark |
| Serverless SQL | I1, I2 | NFR-001, FIN-001 | Gold and BI compute | Fast start and stop | Network rules to configure | High | Low | Higher unit price | Private access needed | High | KEEP | | Cost test |
| Delta Sharing, native | I1 to I3 | FR-005 | Partner access | No file copies | Egress charges | High | Low | Per GB | Strong if federated | High | KEEP | ADR-008 | Revocation test |
| Cloudflare R2 mode | I1, I2 | FR-005, FIN-001 | Avoid repeated egress | No R2 egress fee | Second copy, provider, clustering conflict | Conditional | High | Break-even | New third party | High | DEFER | ADR-008 | POC-5 |
| Entra ID and SCIM | I1, I2 | SEC-001 | Identity | Central lifecycle | Group quality | High | Low | Low | Strong | High | KEEP | | Leaver test |
| Workload identity federation | I1, I2 | SEC-002 | No secrets | Short-lived tokens | Set-up | High | Low | None | Strong | High | KEEP | Documented for Azure DevOps | POC-1 |
| Azure DevOps | All | OPS-002 | Delivery | Approvals | Vendor tool | High | Low | Low | Federated | High | KEEP | | None |
| Terraform | All | OPS-001 | Foundation | Reproducible | Sensitive state | High | Medium | None | State protection | High | KEEP | ADR-010 | Rebuild |
| Databricks bundles | I1 to I3 | OPS-002 | Jobs and pipelines | Versioned release | Overlap if misused | High | Low | None | Service principal | High | KEEP | ADR-010 | Rollback |
| Policy-as-code | P1, I2 | SEC-001 | Prevent unsafe change | Early control | Rule upkeep | High | Low | Low | Strong | High | KEEP | Few rules, blocking | Negative test |
| Data mesh | P1 | GOV-004 | Domain ownership | Business accountability | Maturity | n/a | High | Medium | Federated | High | MERGE | Federated ownership on one platform, ADR-011 | Quarterly review |
| Big-bang migration | None | MIG-001 | Alternative considered | Short overlap | Unacceptable risk | n/a | High | Low overlap | Neutral | n/a | REMOVE | ADR-002 | None |
| Domain waves with dual run | Review | MIG-001 to 003 | Migration | Reversible | Double running cost | High | High | Overlap | Two platforms | High | KEEP (added) | ADR-002 | Pilot |
| Hive metastore federation | Review | MIG-001 | Read legacy metadata during coexistence | One access point | External metastore read-only; storage must be reachable | Conditional | Medium | Low | Unity Catalog | Medium | REQUIRES VALIDATION | Bridge only | POC-3 |

**Result: 28 decisions.** 19 KEEP (one of them, domain waves, added by this review), 1 MERGE, 1 REPLACE, 2 REMOVE, 2 DEFER, 1 OPTIONAL and 2 REQUIRES VALIDATION.
