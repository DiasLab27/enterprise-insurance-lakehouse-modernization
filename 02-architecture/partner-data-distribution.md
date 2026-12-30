# Partner Data Distribution

## Two modes

| | Mode 1: native sharing from Azure | Mode 2: copy to Cloudflare R2, then share |
|---|---|---|
| Data copies | One | Two |
| Egress | Paid by provider on each external read | Paid once per changed GB sent to R2; R2 reads have no egress fee |
| Freshness | Current table | After each clone run |
| Revocation | Stops access at the share | Same, plus control of the copy |
| Third parties | Azure, Databricks | Plus one more |
| Decision | **Selected** | **Deferred** |

## What the documentation says

- Sharing within the same region has no egress cost.
- Deep clone to R2 is a documented way to limit egress. It becomes incremental when the clone is refreshed on a schedule.
- **R2 tables that use Liquid Clustering and V2 checkpoint cannot be shared.** The earlier designs planned both, so the target tables need a specific layout.
- Streaming tables and materialised views cannot be clone sources. Only Gold tables built by dbt as ordinary tables are candidates.
- Deep clone does not copy table history, and catalog properties such as tags are not copied. Protection must be applied again on the copy.
- The pages read do not state an Azure restriction, and they do not confirm every case. A proof of concept is mandatory.

Databricks documentation now uses the name OpenSharing for this product family. This study keeps "Delta Sharing", as in the source designs.

## Access design

| Partner | Data | Control |
|---|---|---|
| Reinsurer | Aggregated or treaty-level claims | View filtered by recipient property |
| Broker | Its own portfolio | View filtered by recipient property |
| Regulator | Formal submission | Controlled export with signature, not a live share |
| Internal application | Customer data | Internal grant, **not** external sharing |

A row filter on the base table is not enough: the documentation says that shared assets protected by such policies can be shared only by a privileged user and that recipients have full access. Partner filtering is therefore built in the shared view.

**Network.** External recipients read files from cloud storage with short-lived access, so private-only storage cannot serve them. Shared products therefore live in a **separate storage account**, limited by a firewall allow-list of partner addresses. Core storage stays private. The access test must prove both points.

Authentication prefers federated recipient identity. Tokens are the fallback, with the documented maximum of one year reduced to 90 days (E5), an IP allow-list and rotation.

## Revocation

Removing a grant stops future reads. It does not recall data already read. The contract must cover retention and deletion at the partner. Cost logic is in the [FinOps review](../04-technical-validation/finops-review.md).
