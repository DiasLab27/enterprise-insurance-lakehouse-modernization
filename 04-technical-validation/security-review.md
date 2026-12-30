# Security Review

## Assessment

The target model is sound on paper. The prototype does not yet meet it. The most serious gap is a product announced for partners that contains customer identifiers. The prototype configures internal recipients only, so no exposure is claimed.

## Trust boundaries and threats

Boundaries are drawn in the [high-level design](../02-architecture/high-level-design.md).

| STRIDE | Scenario | Control | Residual |
|---|---|---|---|
| Spoofing | A partner token is copied | Federated recipient identity, IP list, 90-day limit | Medium |
| Tampering | A legacy job alters an already reconciled period | Freeze, checksum of signed snapshot | Low |
| Repudiation | Nobody admits approving a difference | Signed reconciliation record | Low |
| Information disclosure | Copied HDFS folders keep broad permissions | Copy to a restricted zone; access rebuilt from roles | Medium |
| Information disclosure | Small groups identify a customer in partner data | Minimum group size, no identifier | Medium |
| Denial of service | Change capture fills the source disk | Finite log retention, alert, off switch | Medium |
| Elevation | A delivery identity can change production grants | Separate identities and approval | Low |

## Identity and access

| Actor | May | May not |
|---|---|---|
| Domain analyst | Read own Gold, masked identifiers | Read Bronze or quarantine |
| Claims investigator | See identifiers for assigned cases | Bulk export |
| Actuary | Read pseudonymised detail | See contact data |
| dbt identity | Read Silver, write one Gold schema | Change grants |
| Migration engineer | Read legacy snapshot under time-limited role | Keep the role after the wave |
| Platform administrator | Manage the service | Read domain data by default |

The migration role is a new risk: for a time, a few people see both platforms.

## Secrets

| Credential | Target | Prototype state |
|---|---|---|
| Azure DevOps to Azure | Federated | Client secret present |
| Azure DevOps to Databricks | Federated | Personal token present |
| Databricks to storage | Managed identity | Managed identity |
| Source databases | Vault, rotated | Vault planned |
| Partner access | Federated, or 90-day token | Token |

## Personal data

- Health data can appear in claims, especially bodily injury. It is a special category under GDPR. It gets its own schema, a separate role and no partner sharing by default.
- Fraud scores affect people. Access is limited, the model version is stored and a human decides. The legal basis is an open question.
- Erasure removes data from live tables and history after retention. Partner contracts must repeat the duty. Records under legal hold are excluded and logged.

## Software supply chain

Pinned package versions, private registry, dependency scan and review of third-party dbt packages. A sample dataset in the prototype belongs to a third party and must not be redistributed.

## Incident response

| Incident | First hour |
|---|---|
| Partner credential leaked | Revoke recipient, export audit log, list tables read, inform domain owner |
| Personal data in a share | Revoke, preserve evidence, call the data protection officer, assess the 72-hour notification duty |
| Delivery identity abused | Disable federation rule, compare deployed state with approved version |

## Acceptance

The access matrix passes for each role. No high finding is open. A revoked partner loses access within one hour. No secret variable exists in delivery.
