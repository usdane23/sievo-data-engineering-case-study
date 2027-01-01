# Sievo Data Engineering Case Study

A general, public summary of data engineering work at Sievo. This repository contains documentation only — no proprietary code, data, credentials or secrets.

## Overview

The work involves building and validating data pipelines that bring ERP data into a reliable analytics platform.

## Architecture

```text
ERP source systems
  -> Azure Data Factory ingestion and orchestration
  -> Databricks processing and transformation
  -> SQL-based modelling
  -> ERP data validation and reconciliation checks
  -> Analytics-ready datasets
```

## Tools

- Databricks
- Azure Data Factory (ADF)
- SQL
- ERP source data

## Approach

- Ingested ERP data through orchestrated Azure Data Factory pipelines.
- Transformed and modelled data in Databricks using SQL.
- Validated ERP data for completeness, consistency and reconciliation against expected totals and record counts.
- Investigated data-quality issues and traced them back to source or transformation logic.
- Kept pipelines repeatable, observable and suitable for scheduled operation.

## Results

- More reliable ERP data validation before analytics use.
- Clearer identification of missing, duplicated or inconsistent records.
- A repeatable pipeline architecture from ERP ingestion to analytics-ready data.

## Scope note

This case study describes architecture, tools and outcomes at a general level only. It does not include Sievo code, customer or ERP data, schemas, account identifiers, credentials or internal documentation.

## Links

- [LinkedIn](https://fi.linkedin.com/in/osman-jalloh)
- [fulamans.com](https://fulamans.com)
- [GitHub profile](https://github.com/usdane23)
