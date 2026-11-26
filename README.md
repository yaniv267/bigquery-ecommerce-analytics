
# E-Commerce Sales & Products Analytics (BigQuery & Looker Studio)

An end-to-end cloud data analytics project analyzing e-commerce sales performance, revenue trends, and top-performing brands using **Google BigQuery**, **Python (Pandas)**, **SQL**, and **Looker Studio**.

🔗 **[View Live Interactive Dashboard](https://datastudio.google.com/reporting/eea1f0cc-3a10-4fa0-8f69-a00235fc83f5)**

![E-Commerce Sales & Products Dashboard](dashboard.png)

---

## Project Overview
This project transforms raw e-commerce transactional data from the public Google Cloud dataset (`bigquery-public-data.thelook_ecommerce`) into structured analytical tables and an interactive executive dashboard.

### Key Metrics & Insights
* **Total Revenue:** $2.73M (completed orders)
* **Total Orders:** 44,573
* **Average Order Value (AOV):** $61.52
* **Growth Trend:** Consistent upward trajectory in monthly revenue from 2019 through 2026.
* **Top Brands:** Calvin Klein, Diesel, Carhartt, 7 For All Mankind, and True Religion lead total revenue generation.

---

## Tech Stack
* **Data Warehouse:** Google BigQuery
* **Data Processing & ETL:** SQL & Python (`google-cloud-bigquery`, `pandas`) via BigQuery Notebooks
* **Data Visualization:** Google Looker Studio

---

## Data Pipeline Architecture
1. **Data Extraction & Filtering (SQL):** Joined `order_items` and `products` tables from `thelook_ecommerce`, filtering exclusively for completed orders (`status = 'Complete'`).
2. **Transformation & Enrichment (Python & SQL):**
   * **`sales_summary`:** Aggregated monthly orders, unique customers, and total revenue by category, with Average Order Value (`avg_order_value`) calculated in Python using Pandas and loaded back to BigQuery.
   * **`products_performance`:** Created an analytical table summarizing units sold, total revenue, and average price across brands, categories, and departments.
3. **Visualization (Looker Studio):** Connected both BigQuery tables to build an interactive dashboard featuring KPI scorecards, a monthly revenue trend line chart, a Top 10 brands bar chart, and a dynamic `Category` filter.

---

## Repository Structure
* `ecommerce_analysis.ipynb` – BigQuery Python notebook containing the SQL queries, Pandas transformations, and table creation pipeline.
* `dashboard.png` – Screenshot of the final Looker Studio dashboard.
* `README.md` – Project documentation and live dashboard link.
