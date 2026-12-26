# E-commerce Weekly Business Review (WBR) Analytics

An end-to-end, portfolio-grade **Weekly Business Review (WBR)** analytics project for an e-commerce business. It walks the complete analytics journey: synthetic transactional data in a **MySQL** warehouse, a **Python ETL** pipeline, SQL-built KPI marts, an **Excel** weekly review pack, and a **Power BI** dashboard guide.

> [!IMPORTANT]
> ## Synthetic Data Disclaimer
> **All data in this project is synthetic.** Every order, customer, product, SKU, category, marketplace, courier and revenue figure is artificially generated for demonstration purposes.
> - No real customer, employee, merchant or transaction data is used anywhere in this repository.
> - Any resemblance to real persons, brands, marketplaces or businesses is coincidental.
> - The numbers, KPI values and trends shown in the reports, workbooks and dashboards are **not** actual business results and must not be used for any commercial, financial or investment decision.
> - The purpose of this repository is to demonstrate **analytics engineering and business-review methodology**, not to represent a real company's performance.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Question](#business-question)
3. [Architecture and Data Flow](#architecture-and-data-flow)
4. [Repository Contents](#repository-contents)
5. [The Executed Project Bundle (ZIP)](#the-executed-project-bundle-zip)
6. [Setup Instructions](#setup-instructions)
7. [KPIs and Metrics](#kpis-and-metrics)
8. [Weekly Business Review Workflow](#weekly-business-review-workflow)
9. [Limitations](#limitations)
10. [Tech Stack](#tech-stack)
11. [License and Author](#license-and-author)

---

## Project Overview

A Weekly Business Review is the operating rhythm most e-commerce and retail organisations use to answer one question: *"How did the business perform last week, why, and what do we do about it?"*

This project builds that rhythm as a repeatable, automated pipeline instead of a manual slide deck:

- A normalised **MySQL** warehouse stores order-line grain transactional data plus conforming dimensions (date, product, customer, geography, channel, courier).
- A **Python ETL** layer extracts raw extracts, applies cleansing and business rules, and loads curated tables.
- **SQL** views and stored procedures build weekly KPI marts with prior-period, year-over-year and rolling-4-week comparisons.
- The marts feed an **Excel** weekly review workbook (executive summary, trend charts, category and channel scorecards, exception lists).
- A **Power BI** dashboard guide documents the data model, measures (DAX) and page layout so the same marts can be visualised interactively.

---

## Business Question

The review is structured around five questions leadership actually asks:

1. **Volume** — Are we selling more or fewer units/orders than last week and last year?
2. **Revenue** — Is growth coming from price, mix, volume or new customers?
3. **Profitability** — Are discounts, returns, courier cost and marketplace commissions eating the margin?
4. **Operations** — Are orders shipped on time, cancelled or delayed at an acceptable rate?
5. **Actions** — Which specific categories, SKUs, channels or regions need intervention this week?

---

## Architecture and Data Flow

```
        +----------------------+
        |  Synthetic source    |   orders, order_items, products,
        |  generators (CSV)    |   customers, returns, marketing
        +----------+-----------+
                   |
                   v
        +----------------------+
        |  Python ETL layer    |   extract -> validate -> cleanse
        |  (pandas + loader)   |   -> conform -> load
        +----------+-----------+
                   |
                   v
        +----------------------+
        |  MySQL warehouse     |   staging  ->  curated  ->  marts
        +----------+-----------+
                   |
          +--------+---------+
          |                  |
          v                  v
+-------------------+  +-------------------+
| Excel weekly      |  | Power BI          |
| review workbook   |  | dashboard guide   |
+-------------------+  +-------------------+
```

**Layering convention**

| Layer | Purpose | Naming pattern |
|-------|---------|----------------|
| `raw` | Landing zone, one-to-one with source extracts, never modified | `raw_*` |
| `staging` | Typed, de-duplicated, FK-checked cleansed tables | `stg_*` |
| `curated` | Business-ready facts and conforming dimensions | `dim_*`, `fact_*` |
| `marts` | Weekly KPI aggregations used by reporting tools | `mart_*`, `v_*` |

---

## Repository Contents

```
Ecommerce-Weekly-Business-Review-WBR-Analytics/
|-- README.md                          # This file - project documentation
|-- WBR_Execution_Report.md            # Execution report: run log, results, findings
|-- Ecommerce_WBR_Analytics_Executed.zip   # Complete executed project bundle (downloadable)
|
|-- data/
|   |-- raw/                           # Synthetic source extracts (CSV) - landing zone
|   |-- curated/                       # Cleaned/conformed CSV exports for tooling
|   +-- exports/                       # Generated Excel workbooks and chart images
|
|-- sql/
|   |-- 01_schema.sql                  # DDL: databases, schemas, tables, indexes
|   |-- 02_staging.sql                 # Load and staging transformation scripts
|   |-- 03_curated.sql                 # Fact and dimension build scripts
|   +-- 04_kpi_marts.sql               # Weekly KPI marts and comparison views
|
|-- etl/
|   |-- config.py                      # Paths, connection settings, week definitions
|   |-- extract.py                     # Source readers and schema inference
|   |-- transform.py                   # Cleansing, business rules, KPI derivations
|   |-- load.py                        # MySQL loaders (bulk insert, upsert, truncate-load)
|   +-- run_weekly_etl.py              # Orchestrator: single-command weekly refresh
|
|-- reports/
|   |-- WBR_Weekly_Review.xlsx         # Weekly review workbook (summary + scorecards)
|   +-- WBR_Dashboard_Guide.md         # Power BI model, DAX measures, page-by-page guide
|
+-- docs/
    |-- data_dictionary.md             # Table- and column-level definitions
    |-- kpi_definitions.md             # Formulas, grain and business meaning of each KPI
    +-- assumptions.md                 # Synthetic data generation assumptions
```

> **Note:** The folders above describe the logical structure of the executed project bundle. The bundle is published in this repository as `Ecommerce_WBR_Analytics_Executed.zip`.

---

## The Executed Project Bundle (ZIP)

**File:** `Ecommerce_WBR_Analytics_Executed.zip`

The ZIP is a single, self-contained archive of the fully executed project - the code, the SQL, the synthetic data and the generated reports - so that a reviewer can download it once and reproduce everything without rebuilding the pipeline step by step.

It contains:

- the Python ETL scripts and configuration,
- all SQL DDL and KPI mart scripts,
- the synthetic source data used for the executed run,
- the generated Excel weekly review workbook,
- the Power BI dashboard guide,
- the execution log/output from the run that produced the reported figures.

**How to use it:** download the file from this repository, extract it to a local folder, then follow the [Setup Instructions](#setup-instructions) below.

---

## Setup Instructions

### Prerequisites

| Component | Version | Notes |
|-----------|---------|-------|
| Python | 3.9+ | 3.10 or 3.11 recommended |
| MySQL | 8.0+ | MySQL 8.x used for the executed run |
| MySQL client library | mysql-connector-python 8.x | Used by the loader |
| pandas | 1.5+ | Data wrangling |
| openpyxl / XlsxWriter | latest | Excel workbook generation |
| Power BI Desktop | latest | Optional - only for the dashboard guide |

### 1. Clone the repository

```bash
git clone https://github.com/NITISH2812/Ecommerce-Weekly-Business-Review-WBR-Analytics.git
cd Ecommerce-Weekly-Business-Review-WBR-Analytics
```

### 2. Extract the project bundle

```bash
unzip Ecommerce_WBR_Analytics_Executed.zip -d .
```

### 3. Create a Python virtual environment

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Create the database and load the schema

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS ecommerce_wbr CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;"
mysql -u root -p ecommerce_wbr            sql/01_schema.sql
mysql -u root -p ecommerce_wbr            sql/02_staging.sql
mysql -u root -p ecommerce_wbr            sql/03_curated.sql
mysql -u root -p ecommerce_wbr            sql/04_kpi_marts.sql
```

### 6. Configure the connection

Create a `.env` file in the project root (never commit it):

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=ecommerce_wbr
REPORTING_WEEK_END=2024-06-30
```

You can also override these values in `etl/config.py`.

### 7. Run the weekly ETL

```bash
python etl/run_weekly_etl.py
```

To refresh a different week:

```bash
python etl/run_weekly_etl.py --week-end 2024-06-30
```

### 8. Review the outputs

- **Excel pack:** `reports/WBR_Weekly_Review.xlsx`
- **Query the marts directly:**

```sql
SELECT week_start, week_end, net_revenue, orders, aov,
       return_rate_pct, on_time_delivery_pct
FROM   ecommerce_wbr.mart_weekly_kpi
ORDER  BY week_start DESC
LIMIT  12;
```

- **Power BI:** follow `reports/WBR_Dashboard_Guide.md` to connect Power BI Desktop to the `marts` schema and rebuild the dashboard.

---

## KPIs and Metrics

All KPIs are computed at **order-line grain** and rolled up to the reporting week (Monday-Sunday by default).

### Revenue and demand

| KPI | Definition |
|-----|------------|
| Gross Merchandise Value (GMV) | Sum of `unit_price * quantity` across all order lines |
| Net Revenue | GMV less discounts, cancellations and returns |
| Orders | Count of distinct order IDs with at least one non-cancelled line |
| Units Sold | Sum of `quantity` across non-cancelled order lines |
| Average Order Value (AOV) | Net Revenue / Orders |
| Average Selling Price (ASP) | Net Revenue / Units Sold |
| Basket Size | Units Sold / Orders |

### Growth and comparison

| KPI | Definition |
|-----|------------|
| WoW Growth % | (Current week Net Revenue - Prior week Net Revenue) / Prior week |
| YoY Growth % | Compared against the same ISO week of the previous year |
| Rolling 4-Week Average | Mean of the last four complete weeks, used to smooth week-to-week noise |
| Week-over-Week Variance | Absolute and percentage delta versus the trailing 4-week average |

### Margin and cost

| KPI | Definition |
|-----|------------|
| Discount % of GMV | Total discount value / GMV |
| Gross Margin % | (Net Revenue - Cost of Goods) / Net Revenue |
| Return Rate % | Returned units / Units sold |
| Refund Value | Monetary value of refunds issued in the week |
| Courier / Shipping Cost % | Fulfilment cost / Net Revenue |
| Marketplace Commission % | Platform fees / GMV |
| Contribution Margin | Net Revenue less COGS, discounts, courier cost and commission |

### Operations and service

| KPI | Definition |
|-----|------------|
| Cancellation Rate % | Cancelled orders / Total orders |
| On-Time Delivery % | Orders delivered on or before the promised date / Delivered orders |
| Average Fulfilment Days | Delivery date minus order date, in days |
| Inventory Cover (Days) | Units in stock / Average daily units sold |
| Out-of-Stock SKU Count | SKUs with zero sellable stock during the week |

### Customer and channel

| KPI | Definition |
|-----|------------|
| New vs Repeat Customer Split | % of net revenue from first-time versus returning customers |
| Repeat Purchase Rate % | Customers with 2+ orders in the trailing 90 days / All purchasing customers |
| Revenue by Channel % | Net revenue split across owned site, marketplace apps and B2B |
| Revenue by Category / Region % | Net revenue contribution per category and delivery region |
| Top / Bottom Movers | Largest positive and negative WoW revenue deltas by category and SKU |

---

## Weekly Business Review Workflow

The pipeline is designed to produce a review that can be delivered in under 30 minutes:

1. **Monday morning refresh** - run `run_weekly_etl.py` for the closed week.
2. **Automated exception detection** - the marts flag KPI breaches (return rate, cancellation rate, SLA misses, stock-outs) automatically.
3. **Scorecards** - the Excel workbook renders one scorecard per category and channel with RAG status versus target and versus the trailing 4-week average.
4. **Narrative** - top movers are listed so the reviewer explains *why* a number moved rather than just reporting it.
5. **Actions** - each exception is paired with an owner and a follow-up item for the next review.

---

## Limitations

Please read these carefully - they materially affect how the results should be interpreted.

1. **Synthetic data only.** No real business data is included. KPI values are illustrative and are not the performance of any real company.
2. **Not statistically validated.** The generators produce plausible ranges and seasonality but do not model real demand curves, price elasticity, promotions or external market shocks. Do not infer causal relationships from the outputs.
3. **Simplified domain model.** Real e-commerce estates involve subscriptions, bundles, multi-currency, tax jurisdictions, 3PL splits and marketplace reconciliation. Those are intentionally out of scope here.
4. **No production data engineering controls.** The pipeline has no orchestration (Airflow/Dagster), no CI/CD, no data-quality framework beyond basic validation, no lineage tracking and no incremental/partitioned loading strategy.
5. **No security hardening.** Credentials are read from environment variables for convenience; secret management, encryption at rest and row-level security are not implemented.
6. **Performance is not tuned.** The scripts favour readability over throughput and will not scale to millions of rows without indexing, batching and partitioning work.
7. **Power BI artefacts are a guide, not a `.pbix`.** The dashboard is documented (model, measures, page layout) so it can be rebuilt, because binary dashboard files are not portable across review tooling versions.
8. **Week definitions are fixed.** The default is an ISO Monday-Sunday week; fiscal calendars, 4-4-5 retail calendars and region-specific week boundaries are not modelled.
9. **Currency handling is single-currency.** No FX conversion or rate-history handling is included.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Data warehouse | MySQL 8.0 |
| ETL | Python, pandas, mysql-connector-python |
| Transformation logic | SQL (DDL, views, stored procedures) |
| Reporting pack | Excel (openpyxl / XlsxWriter) |
| Visualisation | Power BI Desktop (guide-based) |
| Documentation | Markdown |

---

## License and Author

Released for **portfolio and educational use**. Please do not redistribute the outputs as real business results.

**Author:** [NITISH2812](https://github.com/NITISH2812)
