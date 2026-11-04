# Large-Scale E-Commerce Data Engineering Pipeline

## Overview

A batch data engineering project that simulates and processes large-scale e-commerce data using **Apache Spark (PySpark)** running locally with Docker.

The project generates millions of records and implements the Medallion Architecture (Bronze, Silver, and Gold) to organize data ingestion, quality validation, and business analytics.

## Dataset

The project generates three datasets:

| Dataset   |    Records | Description           |
| --------- | ---------: | --------------------- |
| Customers |  1,000,000 | Customer information  |
| Products  |    100,000 | Product catalog       |
| Orders    | 10,000,000 | Customer transactions |

The generated data covers the period from January 2024 to January 2026.

## Architecture

### 1. Data Generation

- Generate synthetic e-commerce datasets using Python.
- Use a fixed random seed for reproducibility.
- Simulate data skew in customer order distribution.

### 2. Bronze Layer

- Ingest raw CSV files using PySpark.
- Define explicit schemas.
- Inspect DataFrame schemas and partitions.
- Store ingested datasets in Parquet format.

### 3. Silver Layer

Perform data quality and validation checks:

- NULL value checks.
- Duplicate primary key checks.
- Referential integrity validation.
- Business rule validation.
- Date validation.

### 4. Gold Layer

Create business-oriented analytical datasets:

- Total orders and revenue per customer.
- Total units sold and revenue per product.
- Revenue per category.
- Average product price.
- Daily and monthly revenue.
- Revenue per country.

## Technology Stack

- Python
- Apache Spark (PySpark)
- Docker
- CSV
- Parquet

## Project Structure

```text
ecommerce-data-pipeline/
│
├── data/
│   ├── raw/
│   │   ├── customers.csv
│   │   ├── products.csv
│   │   └── orders.csv
│   │
│   ├── bronze/
│   │   ├── customers/
│   │   ├── products/
│   │   └── orders/
│   │
│   └── gold/
│       ├── customer_orders/
│       ├── product_orders/
│       ├── category_revenue/
│       ├── average_product_price/
│       ├── daily_revenue/
│       ├── monthly_revenue/
│       └── country_revenue/
│
├── scripts/
│   ├── generate_data.py
│   ├── bronze.py
│   ├── silver.py
│   └── gold.py
│
├── docker/
│
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Key Learning Objectives

- Processing large datasets with Apache Spark.
- Understanding Spark DataFrames and partitions.
- Working with CSV and Parquet formats.
- Implementing Medallion Architecture.
- Performing data quality checks.
- Understanding data skew and distributed processing.
- Building analytical datasets using PySpark aggregations and joins.

## Project Status

In Progress.

```

```
