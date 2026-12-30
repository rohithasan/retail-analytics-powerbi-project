# Retail Sales & Profit Analytics — Microsoft Fabric, PySpark, Python & Power BI

An end-to-end analytics engineering and BI migration case study demonstrating how a multi-page Power BI solution (originally built on local CSVs and Python preprocessing) can be modernized onto a **Microsoft Fabric Lakehouse** using **PySpark, Delta tables, a star-schema semantic model, and DirectLake mode**—without rewriting existing report visuals or DAX logic.

---

## Architecture Overview

```mermaid
flowchart LR
    A[Superstore CSV] --> B[Python / pandas<br/>Cleaning & RFM Tiers]
    B --> C[Microsoft Fabric<br/>PySpark Notebooks]
    C --> D[(Fabric Lakehouse<br/>Delta Fact & Dim Tables)]
    D --> E[Fabric SQL Endpoint<br/>& SQL Project]
    D --> F[Fabric Semantic Model<br/>Star Schema / DirectLake]
    F --> G[Power BI Dashboard<br/>6 Interactive Pages]
```

> Detailed architecture breakdown: [Architecture Documentation](images/architecture/Architecture.png)

**Pipeline Flow:**
1. **Data Preparation & Feature Engineering (Python / pandas):** Data quality profiling, type normalization, derived commercial metrics (`Sales per Item`), and customer RFM segmentation.
2. **Lakehouse Ingestion & Modeling (Microsoft Fabric / PySpark):** Ingested cleaned datasets into Fabric Lakehouse **Delta tables**, resolving duplicate dimension keys and separating fact/dimension tables at the proper analytical grain.
3. **SQL Analytics & Semantic Layer (DirectLake + SQL Project):** Built a star-schema **Fabric Semantic Model** running in **DirectLake mode**, backed by an exported Fabric SQL Database Project (`docs/fabric_sql/RetailAnalytics.sqlproj`) documenting schema objects and validation queries.
4. **Interactive Reporting & Decision Support (Power BI — 6 Pages):** Commercial KPIs, RFM customer intelligence, What-If scenario modeling, built-in AI root-cause visuals, and a DirectLake validation view.

---

## Key Engineering Highlights

* **Zero-Rewrite BI Migration Pattern:** Switched the Power BI reporting layer from local flat files to a governed Fabric Lakehouse via DirectLake while preserving existing DAX measures and visual layouts.
* **Dimensional Modeling & Grain Control:** Built explicit fact and dimension Delta tables in PySpark, deduplicating dimension keys during transformation to enforce clean one-to-many star-schema relationships.
* **Hybrid Analytics Logic:** Computed RFM customer segmentation tiers upstream in Python and reused them seamlessly inside Power BI alongside dynamic DAX measures (`AOV`, `CLV`, `Repeat Customer %`).
* **SQL Endpoint & Schema Governance:** Included a version-controlled SQL project (`RetailAnalytics.sqlproj`) alongside example validation queries to verify table grain and metric reconciliation.

---

## Microsoft Fabric Implementation

![Fabric Lakehouse & DirectLake Semantic Model](images/fabric/semantic%20model.png)

* **Ingestion & Transformation (`notebooks/fabric_pyspark`):** PySpark notebooks load curated retail data into OneLake Delta tables, enforcing schema consistency and removing duplicate dimension keys.
* **DirectLake Semantic Model:** Relationships and measures are managed directly on top of Delta tables in Fabric, eliminating scheduled Import-mode data duplication while maintaining interactive query performance.
* **SQL Endpoint Validation (`docs/fabric_sql`):** SQL schema definitions and sanity-check queries validate row counts, join integrity, and aggregated totals against the Power BI layer.

*Additional screenshots of Lakehouse tables, PySpark notebooks, and SQL endpoint queries are stored in `images/fabric/`.*

---

## Power BI Dashboard (6 Pages)

![Key Insights Dashboard](images/powerbi/page1_key_insights.png)

| Page | Focus Area | Key Capabilities |
| :--- | :--- | :--- |
| **1. Key Insights** | Executive Overview | Revenue, profit, margin, and high-level category performance |
| **2. Category & Segment** | Commercial Performance | Category trends, profitability behavior, and YoY comparisons |
| **3. Customer Intelligence & RFM** | Retention & Value | RFM customer tiers (*Loyal* vs. *At-Risk*), repeat vs. new customers, `CLV`, and `AOV` |
| **4. Advanced & Predictive** | Planning & Forecasting | What-If scenario parameters, projected sales, rolling averages, and cumulative trends |
| **5. AI Insights & Root Cause** | Diagnostic Analytics | Key Influencers visual, Anomaly Detection time-series, and Decomposition Tree |
| **6. Fabric DirectLake View** | Platform Validation | Live DirectLake connection validating star-schema relationships directly over Lakehouse Delta tables |

### Core Commercial DAX Measures

```dax
-- Average Order Value
AOV = DIVIDE([Total Sales], [Total Orders])

-- Customer Lifetime Value
CLV = [AOV] * [Frequency Per Customer]

-- Repeat Customer Rate
Repeat Customer % = DIVIDE([Repeat Customers], [Total Customers])
```

*Full page-by-page dashboard screenshots are available in `images/powerbi/`.*

---

## Python Data Preparation & RFM Segmentation

* **Data Quality & Profiling (`pandas`):** Validated data types, null handling, duplicate records, date conversions, and distribution checks (`images/data_cleaning/`).
* **RFM Customer Modeling:** Calculated **Recency** (days since last purchase), **Frequency** (order count), and **Monetary** (total spend) to segment customers into actionable retention tiers, alongside monthly sales trends, top customer rankings, and category rollups.

---

## Repository Structure

```text
retail-analytics-powerbi-project/
├── data/                        # Source & prepared datasets
├── docs/
│   └── fabric_sql/
│       └── RetailAnalytics.sqlproj/dbo  # Exported Fabric SQL schema & validation queries
├── notebooks/
│   └── fabric_pyspark/          # PySpark ingestion & star-schema transformation notebooks
├── powerbi/                     # Power BI report artifacts (.pbix)
├── images/
│   ├── architecture/            # Architecture documentation
│   ├── fabric/                  # Lakehouse, Delta tables, DirectLake model & SQL endpoint captures
│   ├── powerbi/                 # 6-page dashboard screenshots
│   ├── data_loading/            # Ingestion verification
│   ├── data_cleaning/           # Profiling & distribution plots
│   └── transformation-etl/      # RFM & feature engineering outputs
├── LICENSE                      # MIT License
└── README.md
```

---

## Tech Stack

`Microsoft Fabric (Lakehouse, OneLake, DirectLake, SQL Endpoint)` · `PySpark` · `Delta Lake` · `Power BI` · `DAX` · `Power Query (M)` · `Python (pandas)` · `SQL` · `Dimensional Modeling (Star Schema)`

---

## License

This project is licensed under the MIT License — see the `LICENSE` file for details.
