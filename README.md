
# Azure SQL to Databricks Medallion Architecture – Sales Analytics

## Project Overview
This project demonstrates an end-to-end, metadata-driven data engineering pipeline built using **Azure SQL Database** and **Azure Databricks** following the **Medallion Architecture (Bronze, Silver, Gold)**.

The pipeline supports **Full Load, SCD Type 1, and SCD Type 2** incremental data processing and delivers business-ready analytical views.

---

## Architecture
**Source:** Azure SQL Database  
**Processing:** Azure Databricks (PySpark)  
**Storage:** Delta Lake  
**Architecture Pattern:** Medallion (Bronze → Silver → Gold)

---

## Data Flow
1. Ingest raw data from Azure SQL into **Bronze layer** using JDBC.
2. Clean and transform data in **Silver layer**.
3. Apply **SCD Type 1** (Sales) and **SCD Type 2** (Customer) logic.
4. Build **Gold layer views** for analytics and reporting.

---

## Key Features
- Metadata-driven ETL framework
- Incremental loading using watermark columns
- SCD Type 1 and Type 2 implementation
- Delta Lake MERGE operations
- Business-ready Gold layer views

---

## Gold Layer Output
**customer_sales_summary**
- Total sales per customer
- Last order date
- Active / Inactive customer status

---

## Tech Stack
- Azure Databricks
- PySpark
- Azure SQL Database
- Delta Lake
- SQL
- ETL Pipelines

---

## Author
**Aniket Chavan**  
Aspiring Data Engineer (Fresher)
