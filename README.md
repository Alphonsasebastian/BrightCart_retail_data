# BrightCart – Retail Data Engineering & Analytics

## 1. Project Overview

BrightCart is an end-to-end Retail Data Engineering and Analytics project built using Python, PostgreSQL, SQL, Parquet and Power BI.

The project transforms raw retail sales data into reliable, structured and analytics-ready datasets through a Medallion Architecture.

It supports batch ingestion, incremental data processing, data quality validation, dimensional modelling and interactive business intelligence dashboards.

## 2. Project Architecture

The project follows the Medallion Architecture:

- **Source:** Raw retail sales datasets and batch manifests.
- **Bronze:** Raw data ingestion with batch metadata.
- **Silver:** Data cleaning, validation, deduplication and Parquet storage.
- **Gold:** Dimensional data warehouse using a Star Schema.
- **Power BI:** Interactive dashboards connected to Gold-layer tables.

## 3. Technologies Used

- Python
- PostgreSQL
- SQL
- Pandas
- NumPy
- Parquet
- Power BI
- DAX
- Git and GitHub

## 4. Project Structure

```text
BrightCart/
│
├── data/
│   └── source/
│
├── diagrams/
│   └── Sales_Data_Engineering_Diagrams.pptx
│
├── python/
│   ├── generate_data.py
│   ├── bronze_batch_ingestion.py
│   ├── bronze_ingestion.py
│   ├── bronze_to_silver.py
│   ├── clean_data.py
│   ├── data_quality.py
│   ├── ingest_data.py
│   ├── parquet_validation.py
│   ├── reconciliation.py
│   ├── silver_ingestion.py
│   ├── silver_to_gold.py
│   └── validate_data.py
│
├── sql/
│   ├── database_creation.sql
│   ├── dimensional_model.sql
│   ├── dim_date.sql
│   ├── analysis_queries.sql
│   ├── gold_analytics.sql
│   └── performance_optimization.sql
│
├── powerbi/
│   ├── Sales_Dashboard_Submission.pbip
│   ├── Sales_Dashboard_Submission.Report/
│   └── Sales_Dashboard_Submission.SemanticModel/
│
├── Final Sales_Dashboard_Submission .pbix
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 5. Pipeline Workflow

1. Generate source retail sales datasets.
2. Ingest raw data into the Bronze layer.
3. Clean and validate data in the Silver layer.
4. Quarantine invalid records.
5. Transform Silver data into Gold dimensional tables.
6. Load fact and dimension tables into PostgreSQL.
7. Perform incremental data loading.
8. Maintain customer history using Slowly Changing Dimension Type 2.
9. Validate data quality and audit pipeline execution.
10. Connect Power BI to Gold tables for reporting.

## 6. Data Warehouse

The Gold layer follows a Star Schema.

**Dimension Tables**
- DIM_CUSTOMER
- DIM_PRODUCT
- DIM_STORE
- DIM_DATE

**Fact Table**
- FACT_SALES

The fact table stores sales transaction details and connects to the dimension tables for analytical reporting.

## 7. Incremental Processing

The project supports incremental batch processing and customer history tracking using SCD Type 2.

Customer changes are tracked through historical and current dimension records.

## 8. Data Quality

Data quality checks include:

- Duplicate detection
- Missing value validation
- Data type validation
- Invalid record quarantine
- Reconciliation checks
- Fact-to-dimension relationship validation

## 9. Power BI Dashboards

The BrightCart Power BI dashboard contains three analytical pages:

1. **Executive Summary** – Overall sales and business performance.
2. **Products & Discounts** – Product performance and discount analysis.
3. **Customers & Stores** – Customer and store performance analysis.

The dashboards provide insights into revenue, profit, customers, products and retail sales performance.

## 10. Project Outcome

BrightCart demonstrates an end-to-end retail data engineering workflow, combining Python-based data processing, PostgreSQL data warehousing, incremental processing, data quality validation and Power BI business intelligence reporting.

The project showcases practical applications of data engineering and analytics concepts in a retail business environment.