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
