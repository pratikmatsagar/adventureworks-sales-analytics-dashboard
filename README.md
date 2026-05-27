# 📊 AdventureWorks Sales Analytics Dashboard

A professional **Business Intelligence (BI)** and **Sales Analytics** portfolio project using Microsoft **Power BI** to model, analyze, and visualize sales performance, profitability, and customer behavior for a global bicycle manufacturer.

---

## 📌 Project Overview

This project showcases a production-ready **Power BI** dashboard built on the standard **AdventureWorks** dataset. It demonstrates end-to-end data analysis workflows: from data cleaning and transformation in **Power Query**, building an optimized **Star Schema** data model, developing dynamic **DAX (Data Analysis Expressions)** measures, to creating interactive, recruiter-friendly dashboards.

The dashboard delivers actionable insights to stakeholders by monitoring core business health metrics, evaluating product performance, assessing regional trends, and simulating pricing strategy scenarios.

---

## 🏗️ Data Model & Star Schema Overview

The reporting model is built using a clean **Star Schema** structure to ensure optimal calculation speeds and logical filtering.

- **Fact Tables**:
  - `FactSales` (Order quantities, line values, order/shipping calendar keys)
  - `FactReturns` (Returned quantities and reasons)
- **Dimension Tables**:
  - `DimCustomer` (Customer profile demographics and attributes)
  - `DimProduct` (Product specs, categories, subcategories, cost, and pricing)
  - `DimTerritory` (Geographic mapping of regions and countries)
  - `DimDate` (Custom calendar table for robust Time Intelligence)

### Data Model Visual:
![AdventureWorks Star Schema](./data_model.png)

*For an in-depth breakdown of relationships, filter behaviors, and table structures, see the [Data Model Guide](./docs/data_model_guide.md).*

---

## 🎯 Key KPI Reporting & Metrics

The dashboard monitors critical business health indicators using high-impact card visualizations, gauge charts, and trend line charts:

- 💰 **Total Revenue**: **$24.9M**
- 📈 **Total Profit**: **$10.5M**
- 📦 **Total Orders**: **25.2K**
- 🔁 **Return Rate**: **2.2%** (tracked to manage product quality)
- 📊 **Profit Margin**: **~42.2%**

---

## 🖥️ Dashboard Analytics & Features

The report consists of dedicated, interactive views designed for specific analytical purposes:

### 1️⃣ Executive Dashboard (High-Level Summary)
*Designed for leadership to monitor overall sales health at a glance.*
- **Features**: Monthly revenue trends, order distribution by product categories, and top-performing regions.
- **Interactivity**: Dynamic slicers for filtering by year, country, and product category.

### 2️⃣ Product Detail Page (Deep Dive & Forecasting)
*Designed for product managers to evaluate item-level performance.*
- **Features**: Product-specific profit margins, revenue vs. target comparison using gauge charts.
- **Scenario Simulation**: Interactive **What-if Parameter** slider allowing managers to adjust prices dynamically and immediately view simulated vs. actual revenue/profit.

### 3️⃣ Regional & Customer Insights
*Designed to understand demographic trends.*
- **Features**: Geographic distribution of sales, top high-value customers, and correlation between income levels and product preferences.

---

## 🧮 Advanced DAX Concepts Used

The project uses clean, formatted, and optimized **DAX measures** instead of implicit calculations:

- **Row Context vs. Filter Context**: Used iterators (`SUMX`) to multiply unit price by quantity at the row level before aggregation.
- **Time Intelligence**: Implemented `DATEADD` and `TOTALYTD` to calculate Month-over-Month (MoM) revenue growth and Year-to-Date (YTD) aggregates.
- **Performance Optimization**: Created variables (`VAR`) to store intermediate results, reducing database scan times and improving measure readability.
- **Safe Divisions**: Used `DIVIDE()` to handle zero-division scenarios gracefully.

*The full DAX script registry can be reviewed in the [DAX Reference Guide](./docs/dax_reference.md).*

---

## 📈 Business Insights Summary

Through structured data analysis, several key findings were identified to assist operational decisions:
1. **Volume vs. Value Drivers**: The **Accessories** category drives the highest overall order volume, whereas **Bikes** generate the vast majority of total revenue and profit.
2. **Quality Control Warning**: Certain low-cost accessories show return rates exceeding **10%**, suggesting potential quality control issues from specific suppliers.
3. **Regional High-Performers**: North American territories represent the largest sales market, but European regions show higher average profit margins per transaction.
4. **Price Elasticity Insights**: Simulation parameters indicate that a modest **5% price increase** on mid-range Road Bikes could increase profitability by over **$200K** without significantly impacting typical transaction volumes.

---

## 📂 Directory Structure

This repository is structured cleanly for easy navigation and deployment:

```text
adventureworks-sales-analytics-dashboard/
│
├── dashboard/
│   └── adventureworks_sales_dashboard.pbix   # Power BI Dashboard File
│
├── dataset/
│   └── README.md                             # Data Source & Power Query ETL Documentation
│
├── dax/
│   ├── README.md                             # DAX Catalog Index
│   ├── kpi_measures.dax                      # Core KPI Calculations
│   ├── time_intelligence.dax                 # Time & Trend Analytics
│   └── what_if_analysis.dax                  # Scenario Modeling Equations
│
├── docs/
│   ├── README.md                             # Documentation Index
│   ├── data_dictionary.md                    # Data Schema & Columns Dictionary
│   ├── data_model_guide.md                   # Star Schema & Relationship Guide
│   └── dax_reference.md                      # Detailed DAX Calculation Breakdown
│
├── screenshots/
│   └── README.md                             # Dashboard Visual Reference Guide
│
├── data_model.png                            # Star Schema Model Diagram
├── requirements.txt                          # Optional Data Analyst Python Packages
└── README.md                                 # Primary Portfolio Documentation
```

---

## 🔮 Future Enhancements

To build on this foundation, future versions could incorporate:
- **Database Integration**: Migrating source files from static CSVs to an Azure SQL Database or PostgreSQL instance.
- **Automated Refreshes**: Setting up scheduled data refreshes using Power BI Service and On-Premises Data Gateways.
- **Advanced Predictive Analytics**: Utilizing Python/R visual scripting inside Power BI to show sales forecasting and customer churn probabilities.
