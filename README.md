# Osman Jalloh: data engineering case studies

I'm a data engineer in Helsinki. I work in Professional Services at Sievo, a procurement analytics company, where I turn customer ERP data into spend data that procurement and finance teams can trust.

Before this I worked in web analytics, analytics engineering and data analytics at Accenture, Wunder and ABOUT YOU.

## Case studies

| # | Project | Main problem | Skills shown |
| --- | --- | --- | --- |
| 1 | [One reporting currency across 14 SAP systems](01-multi-erp-reporting-currency.md) | The SAP currency fields were empty in some systems | SAP FI, Spark SQL, orchestration, coordination |
| 2 | [Detecting deleted rows in an aggregated source](02-deleted-rows-aggregated-source.md) | Rows vanished at source but stayed in reporting | Incremental loading, change detection, key design |
| 3 | [Adding four business units to a live pipeline](03-extending-a-live-pipeline.md) | Negative spend and missing supplier names | Data validation, root-cause analysis, client work |
| 4 | [Two finance-only SAP integrations](04-finance-only-sap-integrations.md) | No purchase orders or materials, and a lot of internal spend | Configuration over code, scoping, reuse |

## What I work with

- **Languages:** SQL (mostly Spark SQL), Python in Databricks notebooks
- **Platform:** Azure Databricks, Azure Data Factory, Azure Data Lake, Delta tables
- **Source systems:** SAP ECC, SAP R/3, SAP S/4HANA, flat files over SFTP, cloud-to-cloud extraction, web uploads
- **Ways of working:** Git and pull requests in Azure DevOps, data validation workshops, technical documentation, operational handover

## About the content

Customer names, entity names, exact financial figures and internal system details are left out. The code is simplified and rewritten with invented table and column names. It shows the technique and is not production code. All sample data is made up.
