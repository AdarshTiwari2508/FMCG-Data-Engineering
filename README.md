# FMCG Data Engineering Project

An end-to-end FMCG data engineering project implemented in Databricks using PySpark, Delta Lake, and SQL. The project organizes data processing into Bronze, Silver, and Gold layers and includes dimension processing, full and incremental fact loading, a denormalized analytical view, and a Databricks AI/BI dashboard definition.

## Repository contents

The original Databricks export is included in [fmcg_project_source.zip](./fmcg_project_source.zip).

The archive contains:

- `01_setup/`: catalog/schema setup, shared schema utilities, and monthly date-dimension creation.
- `02_dimension_data_processing/`: customer, product, and gross-pricing dimension processing notebooks.
- `03_fact_data_processing/`: full-load and incremental-load fact processing notebooks.
- `FMCG BI 360.lvdash.json`: Databricks dashboard definition.
- `denormalized_table query_fmcg.dbquery.ipynb`: SQL notebook that creates `fmcg.gold.vw_fact_orders_enriched`.

## Pipeline overview

1. **Setup:** creates the `fmcg` catalog and Bronze, Silver, and Gold schemas.
2. **Dimension processing:** reads customer, product, and gross-price CSV inputs and applies transformations into Delta tables.
3. **Fact processing:** includes separate full-load and incremental-load workflows for order facts. The notebooks use Delta Lake tables and enable Change Data Feed on relevant writes.
4. **Analytics:** builds an enriched Gold view by joining fact orders with date, customer, product, and gross-price dimensions.
5. **Dashboard:** the exported `.lvdash.json` file contains the Databricks dashboard configuration.

## Technology

- Databricks
- Apache Spark / PySpark
- Delta Lake
- SQL
- Databricks AI/BI Dashboards

## Before running

The notebooks were exported from a Databricks workspace and may need environment-specific updates:

- Update the shared utilities `%run` path to the location where you place `01_setup/utilities` in your workspace.
- Configure the source storage paths and ensure the cluster or serverless compute has the required permissions.
- Create or select the required catalog and schemas.
- Confirm source CSV files and expected columns are available before running the notebooks.
- Run setup first, then dimension processing, then fact processing, and finally the analytical SQL/dashboard steps.

The source notebooks reference an S3 input location and the `fmcg` catalog. Replace these with your own environment values where required.

## Notes

This repository contains exported project code and dashboard configuration. It does not include the underlying source CSV datasets or live Databricks workspace resources. Dashboard rendering and pipeline execution require a suitably configured Databricks environment.
