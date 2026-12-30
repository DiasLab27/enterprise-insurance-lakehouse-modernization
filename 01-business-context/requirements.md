# Requirements

"Explicit" comes from the anonymised study brief and design documents. "Inferred" is my deduction and needs confirmation.

| ID | Requirement | Origin | Priority |
|---|---|---|---|
| FR-001 | Migrate Hive tables with their history | Explicit | Mandatory |
| FR-002 | Migrate Spark workloads | Explicit | Mandatory |
| FR-003 | Provide data products for policies, claims, risk, fraud and customer 360 | Explicit | Mandatory |
| FR-004 | Support regulatory reporting | Explicit | Mandatory |
| FR-005 | Share data with external partners | Explicit | High |
| FR-006 | Handle nested insurance structures | Explicit | High |
| FR-007 | Ingest files, databases, APIs and streams, including change capture | Explicit | High |
| MIG-001 | Let legacy and target coexist temporarily | Explicit | Mandatory |
| MIG-002 | Prove functional parity through reconciliation | Explicit | Mandatory |
| MIG-003 | Provide cutover and rollback | Explicit | Mandatory |
| MIG-004 | Decommission the legacy platform | Explicit | High |
| GOV-001 | Lineage | Explicit | High |
| GOV-002 | Discovery and classification of personal data | Explicit | High |
| GOV-003 | Data contracts and quality gates | Explicit | High |
| GOV-004 | Federated domain ownership | Explicit | Medium |
| SEC-001 | Row- and column-level access control | Explicit | Mandatory |
| SEC-002 | Deployment without stored secrets | Explicit | High |
| SEC-003 | Isolated environments | Explicit | High |
| SEC-004 | Manage ICT third-party and resilience obligations | Inferred | Mandatory if EU-regulated |
| NFR-001 | At least equal performance for critical workloads | Inferred | High |
| NFR-002 | Scale with claims and policy volumes | Explicit | High |
| NFR-003 | Meet recovery objectives | Inferred | High |
| OPS-001 | Infrastructure as code | Explicit | High |
| OPS-002 | Automated and gated delivery | Explicit | High |
| OPS-003 | Monitoring and operational handover | Explicit | High |
| FIN-001 | Control compute, storage and distribution costs | Explicit | High |
| BUS-001 | Preserve business continuity during change | Explicit | Mandatory |

27 requirements. See the [traceability matrix](../04-technical-validation/requirements-traceability.md).

## Regulatory context, to confirm

| Rule | When it applies | Design effect |
|---|---|---|
| GDPR | Personal data of persons in the EU | Classification, minimisation, erasure |
| DORA | EU insurers, in application since 17 January 2025 | Third-party register, exit strategy, resilience tests |
| Solvency II data quality | EU insurers' technical provisions and reporting | Evidence of completeness, accuracy and appropriateness |
| IFRS 17 | Depends on reporting obligations | History and versioned assumptions |

One prototype used a cloud region outside the EU while the design cited GDPR. The region is therefore an open decision, not a detail.
