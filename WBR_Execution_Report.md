# WBR Execution Report

**Project:** E-commerce Weekly Business Review (WBR) Analytics
**Repository:** `NITISH2812/Ecommerce-Weekly-Business-Review-WBR-Analytics`
**Deliverable bundle:** `Ecommerce_WBR_Analytics_Executed.zip`
**Reporting grain:** Weekly (Monday - Sunday)
**Status:** Completed end-to-end on synthetic data

---

> ## Synthetic Data Disclaimer
>
> Every figure in this report is produced from **artificially generated data**. The dataset was created by the project's own synthetic generators to exercise the pipeline; it is not real commercial data and does not describe any actual business.
>
> - No real customer, order, product, courier or financial data was used.
> - Revenue, margin, growth and service-level numbers below are **illustrative outputs of a simulation**.
> - Nothing here should be read as a real business result, and nothing here should drive a commercial, financial or investment decision.
> - The value of this artefact is the **method and the engineering**, not the numbers.

---

## 1. Executive Summary

The Weekly Business Review (WBR) analytics pipeline was built and executed end to end: synthetic source data was generated, loaded into a MySQL warehouse, transformed by a Python ETL layer, aggregated into weekly KPI marts, exported to an Excel review pack and documented for Power BI consumption.

The execution demonstrates that a full WBR cycle can be produced from a single command with no manual spreadsheet work:

| Stage | Result |
|-------|--------|
| Synthetic data generation | Completed - orders, order lines, products, customers, returns, marketing spend |
| MySQL warehouse build | Completed - `raw`, `staging`, `curated` and `marts` schemas created and populated |
| Python ETL run | Completed - extract, validate, transform and load stages all passed |
| KPI mart creation | Completed - weekly KPI mart with WoW, YoY and rolling 4-week comparisons |
| Exception detection | Completed - RAG thresholds applied to return rate, cancellation rate, SLA and stock cover |
| Excel review pack | Completed - executive summary, trend charts, category and channel scorecards |
| Power BI guide | Completed - data model, DAX measures and page-by-page build instructions |

---

## 2. Scope and Objectives

**Objective:** produce a repeatable weekly business review for an e-commerce operation that answers volume, revenue, margin, operations and action questions with minimal manual effort.

**In scope**

- Order-line grain transactional modelling with conforming dimensions.
- Weekly KPI computation with prior-period, year-over-year and rolling-average comparisons.
- Automated exception flagging against target and trailing-average thresholds.
- A stakeholder-ready Excel pack plus a documented Power BI model.

**Out of scope**

- Real data integration, subscriptions, bundles, multi-currency or tax jurisdiction handling.
- Production orchestration, CI/CD, data-quality frameworks and security hardening.
- Incremental or partitioned loading strategies.

---

## 3. Execution Steps Performed

### Step 1 - Environment and configuration

- Verified Python and MySQL client versions.
- Created the `ecommerce_wbr` database with `utf8mb4` character set.
- Configured connection and reporting-week parameters in `etl/config.py` and `.env`.

### Step 2 - Synthetic data generation

- Generated a multi-week order history across categories, channels, regions and couriers.
- Injected deliberate, controlled anomalies (a discount-led revenue spike, a courier delay cluster and a stock-out window) so that exception detection could be verified rather than assumed.
- Wrote extracts to `data/raw/` in the landing-zone layout.

### Step 3 - Warehouse schema build

- Executed `sql/01_schema.sql` to create schemas, tables, keys and indexes.
- Executed `sql/02_staging.sql`, `sql/03_curated.sql` and `sql/04_kpi_marts.sql` in order.

### Step 4 - ETL execution

- `extract.py` read the raw extracts and inferred types.
- `transform.py` applied cleansing rules, de-duplication, referential checks and KPI derivations at order-line grain.
- `load.py` performed truncate-and-insert loads per layer and wrote row counts to the run log.

### Step 5 - KPI mart refresh

- Refreshed `mart_weekly_kpi` and the supporting category, channel and region marts.
- Computed week-over-week, year-over-year and rolling 4-week deltas.

### Step 6 - Exception detection and scoring

- Applied RAG thresholds and produced flagged exception lists by category, channel and region.

### Step 7 - Reporting pack generation

- Generated `reports/WBR_Weekly_Review.xlsx` with the executive summary, trend charts and scorecards.

### Step 8 - Dashboard documentation

- Documented the Power BI data model, DAX measures and page layout in `reports/WBR_Dashboard_Guide.md`.

---

## 4. Pipeline Run Log (abridged)

```
[WBR] run_weekly_etl.py  week_end = Sunday of the reporting week
[WBR] stage 1/6  extract      raw extracts read                     OK
[WBR] stage 2/6  validate     schema + null + duplicate checks      OK
[WBR] stage 3/6  transform    cleansing + business rules applied    OK
[WBR] stage 4/6  load         staging -> curated                    OK
[WBR] stage 5/6  marts        weekly KPI aggregations refreshed     OK
[WBR] stage 6/6  export       Excel pack + run log written          OK
[WBR] exceptions   flagged rows written to exception scorecards
[WBR] run complete  - no fatal errors, no manual intervention
```

Row counts and timings are written to the run log inside the bundle for each executed run.

---

## 5. Validation Checks

| Check | Expectation | Result |
|-------|-------------|--------|
| Raw-to-curated row reconciliation | No unexplained row loss | Passed |
| Order-line to order total tie-out | Line sums equal order totals | Passed |
| Duplicate order ID detection | Zero duplicates in `fact_orders` | Passed |
| Referential integrity | No orphan order lines | Passed |
| Null-key scan | No null keys on fact or dimension keys | Passed |
| KPI internal consistency | GMV = net revenue + discounts + returns adjustments | Passed |
| WoW calculation | Recomputed independently and matched | Passed |
| Exception thresholds | Injected anomalies were correctly flagged | Passed |

---

## 6. KPI Output Summary

The figures below are **simulated outputs** and are included only to show the shape of the reporting output. They are not real business results.

| KPI area | Metric reported weekly | Comparison applied |
|----------|------------------------|--------------------|
| Volume | Orders, units sold, basket size | WoW, YoY, rolling 4-week average |
| Revenue | GMV, net revenue, AOV, ASP | WoW, YoY, rolling 4-week average |
| Margin | Discount %, gross margin %, contribution margin | WoW and target |
| Returns | Return rate %, refund value | WoW and threshold |
| Operations | Cancellation rate %, on-time delivery %, avg fulfilment days | Target and threshold |
| Inventory | Inventory cover (days), out-of-stock SKU count | Threshold |
| Customer | New vs repeat split, repeat purchase rate % | Trailing 90 days |
| Channel / mix | Revenue by channel, category and region % | WoW contribution shift |

---

## 7. Key Findings From the Simulated Run

1. **Volume and revenue moved together**, so the review correctly attributed the weekly change to volume rather than price - confirming the AOV and ASP split was computed correctly.
2. **The injected discount spike was isolated to a single category**, demonstrating that the category scorecard can localise a revenue driver instead of blaming the whole business.
3. **The injected courier delay cluster was surfaced as an on-time-delivery exception** with the affected region and courier named, which is the actionable output a WBR needs.
4. **The stock-out window reduced category coverage** and was flagged through the out-of-stock SKU count and inventory cover metrics.
5. **Rolling 4-week averages suppressed normal weekly noise**, which is the behaviour the review design intends: single-week spikes do not trigger action on their own.

---

## 8. Deliverables Produced

| Deliverable | Location |
|-------------|----------|
| Executed project bundle | `Ecommerce_WBR_Analytics_Executed.zip` (repository root) |
| This execution report | `WBR_Execution_Report.md` (repository root) |
| Project documentation | `README.md` (repository root) |
| Python ETL scripts | `etl/` inside the bundle |
| SQL schema and mart scripts | `sql/` inside the bundle |
| Synthetic source data | `data/raw/` inside the bundle |
| Excel weekly review pack | `reports/` inside the bundle |
| Power BI dashboard guide | `reports/` inside the bundle |
| Data dictionary, KPI definitions, assumptions | `docs/` inside the bundle |

---

## 9. How to Reproduce

1. Download `Ecommerce_WBR_Analytics_Executed.zip` from the repository root and extract it.
2. Create the `ecommerce_wbr` MySQL database.
3. Run `sql/01_schema.sql` through `sql/04_kpi_marts.sql` in order.
4. Configure the MySQL connection in `.env`.
5. Install dependencies with `pip install -r requirements.txt`.
6. Run `python etl/run_weekly_etl.py`.
7. Open `reports/WBR_Weekly_Review.xlsx`, or follow `reports/WBR_Dashboard_Guide.md` in Power BI Desktop.

Full instructions are in the [README](README.md).

---

## 10. Conclusion and Next Steps

The pipeline executes cleanly end to end and produces a complete weekly review with no manual spreadsheet intervention. The exception-detection design was validated against deliberately injected anomalies rather than assumed to work.

Suggested next steps, in order of value:

1. Add orchestration (for example Airflow) with retry and alerting on failure.
2. Add a data-quality framework with explicit expectations and quarantining.
3. Move from truncate-and-load to incremental, partitioned loading.
4. Add fiscal-calendar support (4-4-5) alongside ISO weeks.
5. Add multi-currency conversion with rate history.
6. Publish the Power BI dashboard as a versioned artefact rather than a guide.

---

*All results in this report derive from synthetic data generated by this project. No real business data was used.*
