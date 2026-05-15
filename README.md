# Snowflake ETL Pipeline

An end-to-end ETL pipeline that extracts, transforms, and loads sales data into a Snowflake cloud data warehouse, demonstrating core data engineering skills including pipeline development, data cleaning, SQL transformation, and analytical view creation.

## Overview

This project builds a full ETL pipeline using Python and Snowflake to process 10,000 sales transactions across two years. Raw data is intentionally injected with data quality issues (null values, negative quantities, empty fields) to simulate real-world data challenges. The pipeline cleans, transforms, and enriches the data inside Snowflake using SQL, creating analytical views that power business insights and visualizations.

## Tech Stack

- Python 3
- Snowflake (cloud data warehouse)
- snowflake-connector-python
- pandas
- numpy
- matplotlib
- seaborn
- python-dotenv
- Jupyter Notebook

## Key Concepts Covered

- End-to-end ETL pipeline development
- Snowflake database, schema, and warehouse management
- Data quality issue detection and resolution
- SQL-based data transformation in a cloud data warehouse
- Analytical view creation for business reporting
- Customer segmentation logic
- Data visualization from warehouse outputs
- Secure credential management with .env

## Pipeline Architecture

### Extract
- Generated 10,000 realistic sales transactions across 5 regions, 5 product categories, and 2,000 unique customers
- Intentionally injected 450 data quality issues including null prices, negative quantities, and empty region fields

### Transform
- Loaded raw data into Snowflake RAW_DATA schema
- Applied SQL-based cleaning and enrichment in TRANSFORMED_DATA schema
- Fixed 200 null prices, 150 negative quantities, and 100 empty regions
- Added 6 calculated fields: gross revenue, net revenue, discount amount, transaction month, day of week, quarter, and year

### Load
- Created 3 analytical views powering business reporting
- MONTHLY_REVENUE: revenue trends and transaction counts by month
- REGIONAL_PERFORMANCE: sales and discount metrics by region and category
- CUSTOMER_SEGMENTS: customer tier classification by lifetime spend

## Results

| Metric | Value |
|--------|-------|
| Total Records Processed | 10,000 |
| Data Quality Issues Resolved | 450 |
| Total Net Revenue | $21,982,940.94 |
| Unique Customers | 1,984 |
| Snowflake Objects Created | 5 |

## Customer Tiers

| Tier | Spend Threshold |
|------|----------------|
| Platinum | Over $10,000 |
| Gold | Over $5,000 |
| Silver | Over $1,000 |
| Bronze | Under $1,000 |

## Snowflake Objects Created

- Database: ETL_PROJECT
- Schemas: RAW_DATA, TRANSFORMED_DATA
- Tables: RAW_TRANSACTIONS, CLEAN_TRANSACTIONS
- Views: MONTHLY_REVENUE, REGIONAL_PERFORMANCE, CUSTOMER_SEGMENTS
- Warehouse: ETL_WAREHOUSE (XSmall, auto-suspend 60s)

## How to Run

1. Clone the repo
2. Create a free Snowflake trial account at snowflake.com
3. Create a .env file in the project folder with your credentials:
4. Install dependencies:
pip install snowflake-connector-python pandas numpy matplotlib seaborn python-dotenv
5. Open snowflake-etl-pipeline.ipynb in Jupyter
6. Run all cells top to bottom
