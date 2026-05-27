# 🧮 DAX (Data Analysis Expressions) Measures

This directory catalogs the **DAX formulas** written to build dynamic calculations, custom metrics, and time-intelligence functions for the AdventureWorks Sales Analytics Dashboard.

## 📌 Key DAX Categories

### 1️⃣ Core KPI Metrics
Used to track high-level business performance on the Executive Page.
- **Total Revenue**: Sums total sales.
- **Total Cost**: Combines product costs for margin calculations.
- **Total Profit**: Calculated as Revenue minus Cost.
- **Total Orders**: Distinct counts unique sales transactions.
- **Return Rate**: Computes returns relative to items ordered.

### 2️⃣ Time Intelligence
Enables Month-over-Month (MoM), Year-over-Year (YoY), and Running Total analyses.
- **Previous Month Revenue**: Fetches revenue from the prior calendar month.
- **Revenue MoM Growth %**: Measures the percentage change in sales month-over-month.
- **YTD Revenue**: Calculates cumulative revenue for the fiscal year.

### 3️⃣ Simulation & What-If Analysis
Powers the interactive slider that allows managers to forecast profit changes based on price adjustment percentages.
- **Adjusted Price**: Models price fluctuations.
- **Adjusted Revenue**: Re-calculates total sales based on simulated pricing.
- **Adjusted Profit**: Evaluates the simulated margin against actual performance.

---

*For the raw DAX scripts, please refer to the files in this directory:*
- [kpi_measures.dax](./kpi_measures.dax) - Core Business Indicators
- [time_intelligence.dax](./time_intelligence.dax) - Trend and Calendar Analysis
- [what_if_analysis.dax](./what_if_analysis.dax) - Scenario Simulation Models
