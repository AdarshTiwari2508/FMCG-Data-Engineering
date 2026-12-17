# FMCG Data Engineering Project

An end-to-end FMCG data engineering pipeline built with **Databricks, PySpark, Delta Lake, and SQL**. The project ingests customer, product, pricing, and order data; processes it through Bronze, Silver, and Gold layers; supports full and incremental order loads; and prepares an enriched analytical view for BI reporting.

## Project architecture

```mermaid
flowchart TD
    A["Source CSV files in S3"] --> B["Bronze: raw Delta tables"]
    B --> C["Silver: cleaning and standardization"]
    C --> D["Gold: dimension and fact tables"]
    D --> E["Enriched Gold SQL view"]
    E --> F["Databricks AI/BI dashboard"]
    G["Full order load"] --> B
    H["Incremental order load"] --> B
```

The notebooks use a Medallion-style layout:
- **Bronze** stores ingested source data in Delta tables and captures file metadata and read timestamps.
- **Silver** applies data-quality and standardization logic.
- **Gold** publishes curated dimension and fact tables for analytics.

## Repository structure

```text
FMCG-Data-Engineering/
├── 01_setup/
│   ├── setup_catalog.py
│   ├── utilities.py
│   └── dim_date_table_creation.py
├── 02_dimension_data_processing/
│   ├── 01_customer_data_processing.py
│   ├── 2_products_data_processing.py
│   └── 3_pricing_data_processing.py
├── 03_fact_data_processing/
│   ├── 1_full_load_fact.py
│   └── 2_incremental_load_fact.py
├── denormalized_table query_fmcg.dbquery.ipynb
├── FMCG BI 360.lvdash.json
└── README.md
```

## Pipeline components

### 1. Setup
- Creates the `fmcg` catalog and the `bronze`, `silver`, and `gold` schemas.
- Defines shared schema-name variables.
- Generates a monthly date dimension with date key, year, month, quarter, and year-quarter attributes.

### 2. Dimension processing
- **Customers:** removes duplicate customer IDs, trims and title-cases names, standardizes city values, applies selected city corrections, and creates customer attributes such as market, platform, and channel.
- **Products:** removes duplicate product IDs, standardizes category and product naming, derives division and variant attributes, and generates a deterministic product code.
- **Gross pricing:** parses month values in multiple date formats, validates and normalizes gross prices, joins pricing records to products, and prepares year-based pricing attributes.

The dimension notebooks write Bronze and Silver Delta tables, create Gold staging tables, and merge the curated records into parent Gold dimensions.

### 3. Fact processing
- **Full load:** processes the available order data, applies cleansing and deduplication, enriches orders with product codes, and publishes fact data.
- **Incremental load:** reads new CSV files from a landing path, appends them to Bronze, stages the incoming batch, moves processed files, applies transformations, and uses Delta Lake `MERGE` operations to upsert Silver and Gold data.
- Both workflows aggregate child-level order quantities to a monthly grain by date, product, and customer before merging into the parent Gold fact table.

### 4. Analytical SQL view
The SQL notebook creates `fmcg.gold.vw_fact_orders_enriched` by joining the Gold fact table with date, customer, product, and gross-price dimensions. It exposes descriptive attributes and calculates:

`total_amount_inr = sold_quantity × price_inr`

### 5. BI dashboard

The repository includes the exported Databricks AI/BI dashboard definition, `FMCG BI 360.lvdash.json`, plus rendered screenshots from the **Sales Insights** page.

#### Dashboard screenshots

![Sales Insights dashboard overview](screenshots/sales-insights-overview.webp)

*Overview: global filters, KPI cards, revenue by channel, and top 10 products.*

![Revenue trend and customer/product performance](screenshots/sales-insights-trends-customers.webp)

*Revenue by month, customer performance table, and top 10 variants.*

![Product price versus quantity](screenshots/sales-insights-product-analysis.webp)

*Product-level scatter/bubble analysis: average price (INR) versus total quantity, with bubble size representing total revenue.*

#### KPI snapshot

The uploaded dashboard screenshots show the following displayed values with the Year, Quarter, Month, and Channel filters set to **All**:

| KPI | Displayed value |
|---|---:|
| Total Revenue | 119.9B |
| Total Quantity | 39M |
| Total Orders | 101.2K |
| Unique Customers | 53 |
| Unique Products | 133 |
| Average Price (INR) | 4.1K |

The monthly revenue chart displays these rounded values: January 6.2B, February 6.6B, March 4.6B, April 5.2B, May 5.4B, June 6.6B, July 6.4B, August 6.2B, September 12.9B, October 17.3B, November 20.8B, and December 21.8B. These are the compact, rounded values visible in the screenshot, not unrounded source totals.

Other visuals include revenue by channel, top 10 products by total revenue, customer performance, top 10 variants by revenue, and product price versus quantity.

**Export synchronization note:** the screenshots show six KPI cards, including Total Orders, Unique Customers, Unique Products, and Average Price. The checked `FMCG BI 360.lvdash.json` export contains an older Sales page layout with only two counter widgets. Re-export the latest dashboard definition from Databricks and replace the JSON file so the importable dashboard matches these screenshots. The screenshots document the rendered dashboard; the JSON file is its importable configuration, not a hosted dashboard.


## Technology stack

- Databricks
- Apache Spark / PySpark
- Delta Lake
- Spark SQL
- Databricks AI/BI Dashboards
- Amazon S3 (source file location used in the exported notebooks)

## Run order

1. Configure the Databricks workspace, compute, catalog permissions, and source storage paths.
2. Run `01_setup/setup_catalog.py`.
3. Run `01_setup/dim_date_table_creation.py`.
4. Run customer and product dimension processing.
5. Run gross-price processing after the product Silver table is available.
6. Run either the full order load for an initial load or the incremental order load for new files.
7. Run the denormalized SQL notebook to create the enriched view.
8. Import the dashboard definition into Databricks and configure its data connections as needed.

## Configuration before running

The exported notebooks contain workspace- and environment-specific references. Update these for your own Databricks setup:

- The dimension and fact notebooks use the relative `%run ../01_setup/utilities` reference. Preserve the repository folder layout when importing notebooks into Databricks.
- The notebooks expose a `source_bucket` widget (default: `your-bucket-name`). Set it to your actual S3 bucket name and confirm the landing/processed folder layout and access permissions.
- Confirm the expected CSV files and columns are available.
- Ensure the required parent Gold dimension and fact tables exist before running the merge steps.

## Data and execution notes

- The source CSV datasets and live Databricks workspace resources are not included in this repository.
- The notebooks are exported source code; execution depends on compatible Databricks compute, permissions, storage, schemas, and input data.
- The Python and SQL source files are included individually so reviewers can inspect the implementation directly on GitHub.
