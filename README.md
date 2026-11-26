# Large-Scale E-Commerce Data Pipeline (PySpark + Docker)

A batch data engineering project that generates and processes large-scale e-commerce data with Apache Spark (PySpark) running locally in Docker, using the Medallion architecture (Bronze, Silver, Gold).

## Scale

| Dataset | Records |
| --- | ---: |
| Customers | 1,000,000 |
| Products | 100,000 |
| Orders | 10,000,000 |

## Pipeline

1. **Data generation** (`generate_raw_data.py`): synthetic CSV data with a fixed random seed and simulated order skew.
2. **Bronze** (`retail_bronze.py`): ingest raw CSV with explicit schemas and store as Parquet.
3. **Silver** (`retail_silver.py`): data quality checks (nulls, duplicate keys, referential integrity, business rules, dates).
4. **Gold** (`retail_gold.py`): analytics tables such as revenue per customer, product, category, country, and daily and monthly revenue.

## Tech stack

Python, Apache Spark (PySpark), Docker, Parquet

## Details

Full documentation, structure and code are in [`retail-analytics-pyspark-main/`](retail-analytics-pyspark-main/README.md).

Status: in progress.
