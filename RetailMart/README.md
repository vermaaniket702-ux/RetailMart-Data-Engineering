# RetailMart Analytics Platform

A centralized data-engineering platform that turns RetailMart's scattered raw CSV files into business-ready insights, built on the **Medallion Architecture** (Bronze → Silver → Gold) using **PySpark**, **Spark SQL**, and **Delta Lake** on **Databricks**.

---

## The problem

RetailMart, a fast-growing e-commerce company, couldn't answer basic business questions - *which products are trending? which customers are about to churn? what was last month's revenue?* - because its data sat in disconnected raw files (orders, customers, products, payments) with no central place to analyze it.

This project builds the platform that fixes that: raw data is ingested, cleaned, given history, and served as tables the business can query directly.

---

## How to run

The project targets **Databricks Free Edition** (serverless compute + Unity Catalog). There are
two things to place: the **data** (goes in a Unity Catalog volume) and the **notebooks** (go in
the Workspace).

### Step 1 - Upload the CSVs to a Unity Catalog volume

1. Left sidebar -> **Catalog**.
2. Open the **`workspace`** catalog -> **`default`** schema.
3. **Create -> Volume**, name it `retailmart`.
4. Open the volume -> **Upload to this volume**, and add all five `raw_*_dataset.csv` files.

Your files will then live at exactly the path the notebooks expect:

```
/Volumes/workspace/default/retailmart/raw_orders_dataset.csv
/Volumes/workspace/default/retailmart/raw_customers_dataset.csv
/Volumes/workspace/default/retailmart/raw_items_dataset.csv
/Volumes/workspace/default/retailmart/raw_payments_dataset.csv
/Volumes/workspace/default/retailmart/raw_products_dataset.csv
```

This matches the config at the top of every notebook:

```python
RAW_PATH = "/Volumes/workspace/default/retailmart/"
CATALOG  = "workspace"
SCHEMA   = "default"
```

### Step 2 - Import the notebooks

**Workspace** -> your folder -> **Import** -> **File**, and add the seven `.ipynb` files (or import
them together as a `.zip`).

### Step 3 - Run

Attach each notebook to **Serverless** compute, then run in this order:

**Pipeline (required, in order):**

```
05_bronze   ->   06_silver   ->   07_gold
```

**Standalone demos (any order, independent of the pipeline):**

```
01_python_pandas_cleaning
02_sql_analytics
03_pyspark_revenue_at_scale
04_delta_lake_scd2
```

> **Why the order matters:** `06_silver` reads the `bronze_*` tables, and `07_gold` reads the
> `silver_*` tables. Running Silver before Bronze (or Gold before Silver) will fail with a
> "table not found" error — that's expected. Notebooks 01–04 don't depend on the pipeline and can
> be run any time.

---

## Architecture

Data flows in one direction only : **Bronze -> Silver -> Gold**. Each layer is a set of managed Delta tables, so every stage is versioned and reproducible.

```
  raw CSVs  (in a Unity Catalog volume)
     │
     ▼
┌──────────┐   exact copy + ingestion metadata          notebook 05_bronze
│  BRONZE  │   bronze_orders, bronze_customers, ...
└────┬─────┘
     │  type · dedupe · validate · derive
     ▼
┌──────────┐   cleaned & conformed                       notebook 06_silver
│  SILVER  │   silver_orders, silver_customers, ...
└────┬─────┘
     │  aggregate per business question
     ▼
┌──────────┐   business-ready                            notebook 07_gold
│   GOLD   │   gold_monthly_revenue, gold_customer_360, ...
└────┬─────┘
     │
     ▼
   BI / self-serve analytics
```

Everything is stored as **managed Unity Catalog tables** in `workspace.default` (no DBFS or
`/tmp` paths), which is what makes the project run on Databricks Free Edition serverless.

---

## Datasets

Five raw CSV files, all of which join cleanly (every primary key is unique and every foreign key
resolves):

| Dataset     | Rows   | Grain                    | Keys                                       |
|-------------|--------|--------------------------|--------------------------------------------|
| `customers` | 15,000 | one row per customer     | `customer_id`                              |
| `orders`    | 50,000 | one row per order        | `order_id`, `customer_id`                  |
| `items`     | 86,328 | one row per order line   | `order_id`, `order_item_id`, `product_id`  |
| `payments`  | 57,388 | one row per payment split| `order_id`, `payment_sequential`           |
| `products`  |  3,000 | one row per product      | `product_id`                               |

> **Data-quality note:** `order_delivered_customer_date` is null for ~25k orders. This is
> *correct*, not dirty — cancelled or still-processing orders were never delivered, so they have
> no delivery date. Every delivered order does have one. The pipeline treats these nulls as
> meaningful rather than dropping them.

---

## Notebook summary

The project has **7 notebooks**. The first four are standalone teaching/analysis notebooks that
demonstrate each technique; the last three are the actual production pipeline (the Medallion
layers). Notebooks 05 → 06 → 07 must run in order because each reads the tables the previous one
wrote.

| # | Notebook | Role | Reads | Writes |
|---|----------|------|-------|--------|
| 01 | `01_python_pandas_cleaning` | Explore & profile | CSVs (Pandas) | nothing |
| 02 | `02_sql_analytics` | Answer business Qs in SQL | CSVs → temp views | nothing |
| 03 | `03_pyspark_revenue_at_scale` | Revenue with PySpark | CSVs | nothing |
| 04 | `04_delta_lake_scd2` | Product history (SCD2) | products CSV | `dim_product` |
| 05 | `05_bronze` | **Pipeline: ingest** | CSVs | `bronze_*` |
| 06 | `06_silver` | **Pipeline: clean** | `bronze_*` | `silver_*` |
| 07 | `07_gold` | **Pipeline: aggregate** | `silver_*` | `gold_*` |

---

Full list of tables created:

| Layer  | Tables |
|--------|--------|
| Bronze | `bronze_orders`, `bronze_customers`, `bronze_items`, `bronze_payments`, `bronze_products` |
| Silver | `silver_orders`, `silver_customers`, `silver_items`, `silver_payments`, `silver_products` |
| Gold   | `gold_monthly_revenue`, `gold_product_performance`, `gold_customer_360`, `gold_order_funnel` |
| Dim    | `dim_product` (from notebook 04, SCD2) |

---

## Tech stack

Python · Pandas · Spark SQL · PySpark (DataFrame API) · Delta Lake (MERGE, SCD2, time travel) ·
Databricks Serverless · Unity Catalog · Medallion Architecture
