# E-commerce Sales and Customer Analytics Pipeline

## Project Overview

This project focuses on building an end-to-end data engineering pipeline using the Brazilian E-Commerce Public Dataset by Olist.

The pipeline processes raw e-commerce data and transforms it into structured datasets that can be used for sales and customer analytics.

## Project Objectives

- Ingest raw e-commerce data using Python.
- Store raw data in the Bronze layer.
- Clean and transform data using PySpark.
- Store processed data in the Silver layer.
- Create analytical tables using SQL in the Gold layer.
- Orchestrate pipeline tasks using Apache Airflow.
- Perform data quality checks and testing on data.

## Technology Stack

- Python
- SQL
- PySpark
- Databricks
- Apache Airflow
- Git and GitHub

## Architecture

This project follows the Medallion Architecture:

1. Bronze Layer – Stores raw ingested data.
2. Silver Layer – Stores cleaned and transformed data.
3. Gold Layer – Stores business-ready analytical data.

## Dataset

Brazilian E-Commerce Public Dataset by Olist.

Dataset Source:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Project Structure

- notebooks/ – Databricks notebooks for development and execution.
- src/ – Reusable Python modules.
- sql/ – SQL queries and scripts.
- airflow/ – Airflow DAGs for workflow orchestration.
- data/ – Data-related files.
- docs/ – Detailed project documentation.
- tests/ – Testing and data quality checks.

## Project Status

Data Ingestion and Exploration Phase.

## Daily Progress

## Day 2 – Data Ingestion and Bronze Layer

### Tasks Completed
- Downloaded the Brazilian E-Commerce Public Dataset by Olist.
- Uploaded all 9 CSV files to Databricks.
- Created a Unity Catalog Volume named `ecommerce_raw`.
- Accessed raw CSV files using PySpark.
- Loaded all 9 datasets into separate PySpark DataFrames.
- Explored the Orders dataset.
- Checked schema, NULL values and duplicate records.
- Verified record counts of all datasets.

### Technologies Used
- Python
- PySpark
- Databricks
- Unity Catalog Volumes
- CSV
- Medallion Architecture

## Day 3: Bronze Layer Implementation

### Objective
Implemented the Bronze Layer to store raw e-commerce datasets in Delta format using Databricks and PySpark.

### Tasks Completed

- Created the Bronze Layer directory in Databricks Volumes.
- Loaded all 9 CSV datasets from the raw data folder.
- Used Python dictionaries and loops to manage multiple datasets.
- Read CSV files into PySpark DataFrames.
- Added ingestion_timestamp to track when data was ingested.
- Added source_file to maintain source file information.
- Stored all 9 datasets in Delta format in the Bronze Layer.
- Verified the saved Bronze datasets by reading them back.

### Key Learnings

- PySpark DataFrames
- Python Dictionaries and Loops
- Data Ingestion
- Metadata Columns
- Delta Lake
- Bronze Layer Implementation

### Status
**Day 3: Completed**

---

## Day 4: Silver Layer Implementation

### Objective
Implemented the Silver Layer to perform data quality checks, identify data issues, and store validated datasets using PySpark and Delta Lake.

### Tasks Completed

- Loaded all 9 datasets from the Bronze Layer.
- Inspected dataset schemas, columns, and sample records.
- Checked NULL values across all datasets.
- Identified exact duplicate records.
- Checked duplicate identifiers wherever applicable.
- Checked empty strings in string columns.
- Preserved meaningful NULL values instead of removing valid records.
- Removed exact duplicate records from the Geolocation dataset.
- Identified and corrected CSV parsing issues in the Order Reviews dataset.
- Saved the corrected Order Reviews dataset separately in the Bronze Layer.
- Saved all 9 datasets in the Silver Layer using Delta format.
- Verified Silver datasets by comparing original and saved record counts.

### Silver Layer Datasets

1. Customers
2. Orders
3. Order Items
4. Order Payments
5. Order Reviews
6. Products
7. Sellers
8. Geolocation
9. Category Translation

### Key Learnings

- Data Quality Checks
- NULL Value Handling
- Duplicate Detection and Removal
- PySpark DataFrame Operations
- Delta Lake
- Bronze-to-Silver Data Transformation
- Data Validation and Verification

### Status
**Day 4: Completed**

---

## Next Steps

**Day 5: Gold Layer Implementation**
