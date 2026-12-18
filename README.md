# Vendor Performance & Inventory Optimization Analytics

An end-to-end data analytics project built with **Python, SQL (SQLite), Excel, and Power BI** to analyze vendor profitability, sales concentration, and inventory turnover.

## Key Metrics & Insights
* **$441.41M** in total sales, **$307.34M** in purchases, and **$134.07M** in gross profit (**38.72%** margin).
* **Top 10 vendors** drive **65.7%** of total purchase contribution.
* Identified **$2.71M** in unsold inventory capital and isolated low-turnover vendors (**0.615–0.766** stock turnover) for targeted clearance and promotional focus.
* Built custom DAX summary tables (`BrandPerformance`, `LowTurnoverVendor`) using `PERCENTILEX.INC` (15th sales / 85th margin percentiles) to spotlight high-margin, low-volume target brands.

## Tools Used
* **Python (Pandas, NumPy):** Data ingestion (`ingestion_db.py`), cleaning, and feature engineering (`get_vendor_summary.py`).
* **SQL (SQLite):** Data aggregation, joins, and indexing for `vendor_sales_summary`.
* **Power BI & DAX:** Interactive executive dashboard, KPI cards, and percentile segmentation.
