# Official Documentation

Read on 30 December 2026. Check again before relying on a detail.

| Ref | Subject | Finding used | Link |
|---|---|---|---|
| D-01 | PostgreSQL connector | Public preview; version 13+; primary; slot management | [Pipeline](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/postgresql-pipeline), [source set-up](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/postgresql-source-setup) |
| D-02 | dbt on Databricks | Clustering options and incremental strategies | [Configuration](https://docs.getdbt.com/reference/resource-configs/databricks-incremental-models) |
| D-03 | Hive metastore federation | Read-only for external metastore; supported versions | [Concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts) |
| D-04 | HDFS to ADLS Gen2 | Appliance and copy approaches, permissions | [Migration guide](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-migrate-on-premises-hdfs-cluster) |
| D-05 | Parquet to Delta | Conversion options; incremental clone in preview | [Options](https://learn.microsoft.com/en-us/azure/databricks/migration/parquet-to-delta-lake), [clone](https://learn.microsoft.com/en-us/azure/databricks/delta/clone-parquet) |
| D-06 | Sharing | Views, recipient properties, token lifetime | [Create a share](https://docs.databricks.com/aws/en/delta-sharing/create-share), [tokens](https://docs.databricks.com/aws/en/opensharing/create-recipient-token), [federation](https://docs.databricks.com/aws/en/opensharing/create-recipient-oidc-fed) |
| D-07 | Sharing from R2 | Deep clone pattern; clustering with V2 checkpoint cannot be shared | [Manage egress](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-egress), [R2 locations](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/external-locations-r2), [clone](https://docs.databricks.com/aws/en/delta/clone) |
| D-08 | Federated identity | Azure DevOps documented | [Federation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation) |
| D-09 | Purview | New governance accounts closed; support ends 12 November 2027 | [Connector page](https://learn.microsoft.com/en-us/purview/register-scan-azure-databricks-unity-catalog), [announcement](https://techcommunity.microsoft.com/blog/microsoft-security-blog/a-next-step-in-the-evolution-of-the-microsoft-data-governance-strategy/4572227) |
| D-10 | OpenLineage | Databricks start-up script; dbt support | [Databricks](https://openlineage.io/docs/integrations/spark/quickstart/quickstart_databricks), [dbt](https://openlineage.io/docs/integrations/dbt) |
| D-11 | Unity Catalog | One metastore per region; lineage scope; external lineage | [Practices](https://docs.databricks.com/aws/en/data-governance/unity-catalog/best-practices), [lineage](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage), [external](https://docs.databricks.com/aws/en/data-governance/unity-catalog/external-lineage) |
| D-12 | Liquid Clustering | Four keys; incompatible with partitions and Z-order | [Clustering](https://docs.databricks.com/aws/en/delta/clustering) |
| D-13 | Pipeline limits | Concurrent updates and datasets | [Limits](https://docs.databricks.com/aws/en/ldp/limitations) |
| D-14 | Bundles | Renamed Declarative Automation Bundles | [Bundles](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/) |
| D-15 | Azure egress price | Tiers by volume | [Bandwidth](https://azure.microsoft.com/en-us/pricing/details/bandwidth/) |
| D-16 | R2 price | Storage and requests; new price from 2027 | [R2 pricing](https://developers.cloudflare.com/r2/pricing/) |
| D-17 | DORA | Application date and third-party risk | [European authority](https://www.eiopa.europa.eu/digital-operational-resilience-act-dora_en) |
| D-18 | Migration tools | Assessment and conversion; Hive coverage to check | [UCX](https://databrickslabs.github.io/ucx/), [Lakebridge](https://databrickslabs.github.io/lakebridge/) |

Some pages describe Databricks on AWS. Equivalent behaviour on Azure is confirmed only where an Azure page is listed.

## Not verified

Accuracy of automated classification on insurance data (the [feature](https://docs.databricks.com/aws/en/release-notes/data-classification/) is generally available), Kafka authentication options, private-network behaviour of federated delivery, reading HDFS-resident tables through federation, and official Databricks unit prices.
