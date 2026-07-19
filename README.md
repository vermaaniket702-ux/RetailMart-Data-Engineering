#  RetailMart Data Engineering Project

RetailMart is an end-to-end data engineering project built on **Databricks** using **PySpark**, **SQL**, and **Delta Lake**. The project demonstrates how raw retail data is transformed into clean, analytics-ready datasets using the **Medallion Architecture (Bronze, Silver, Gold)**.

##  Project Overview

The pipeline performs the following tasks:

- Ingests raw retail datasets into the Bronze layer.
- Cleans, validates, and transforms data in the Silver layer.
- Creates business-ready Gold tables for reporting and analytics.
- Implements Slowly Changing Dimension (SCD Type 2) using Delta Lake.
- Generates insights such as monthly revenue, customer 360, product performance, and order funnel analysis.

## 🛠️ Tech Stack

- Databricks
- PySpark
- SQL
- Delta Lake
- Unity Catalog
- Delta Tables
- Window Functions
