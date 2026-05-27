# 🧮 DAX Measures Reference Guide

This reference document details the DAX (Data Analysis Expressions) measures designed for the **AdventureWorks Sales Analytics** dashboard, outlining the syntax, purpose, and evaluation context of each calculation.

---

## 💰 Sales and Financial Performance

### 1. Total Revenue
* **Syntax**:
  ```dax
  Total Revenue = 
  SUMX(
      FactSales,
      FactSales[OrderQuantity] * RELATED(DimProduct[ProductPrice])
  )
  ```
* **Description**: Iterates through each row in `FactSales` (Row Context), fetches the corresponding product retail price from `DimProduct` using `RELATED()`, multiplies them, and sums the total.
* **Why not `SUM`?**: Since price is stored in the Product table and quantity is in the Sales table, an iterator (`SUMX`) is required to compute line-level amounts before summing.

### 2. Total Cost
* **Syntax**:
  ```dax
  Total Cost = 
  SUMX(
      FactSales,
      FactSales[OrderQuantity] * RELATED(DimProduct[ProductCost])
  )
  ```
* **Description**: Iterates through each row in `FactSales`, fetches the cost from `DimProduct`, and computes the sum of goods cost.

### 3. Total Profit
* **Syntax**:
  ```dax
  Total Profit = [Total Revenue] - [Total Cost]
  ```
* **Description**: Subtracts total manufacturing/procurement cost from total sales revenue. Evaluates within the active Filter Context of the visual.

### 4. Profit Margin %
* **Syntax**:
  ```dax
  Profit Margin % = 
  DIVIDE(
      [Total Profit],
      [Total Revenue],
      0
  )
  ```
* **Description**: Computes the profit margin ratio.
* **Best Practice**: `DIVIDE()` handles division-by-zero errors automatically and safely returns the third argument (0) instead of throwing an error or showing `infinity`.

---

## 📈 Time Intelligence & Growth Analytics

### 1. Previous Month Revenue (Revenue PM)
* **Syntax**:
  ```dax
  Revenue PM = 
  CALCULATE(
      [Total Revenue],
      DATEADD(DimDate[Date], -1, MONTH)
  )
  ```
* **Description**: Evaluates the `[Total Revenue]` measure in a modified filter context, shifting the selected date range back by exactly one calendar month.

### 2. Revenue Month-over-Month (MoM) Growth %
* **Syntax**:
  ```dax
  Revenue MoM Growth % = 
  VAR CurrentMonthRevenue = [Total Revenue]
  VAR PreviousMonthRevenue = [Revenue PM]
  VAR RevenueGrowth = CurrentMonthRevenue - PreviousMonthRevenue
  RETURN
      DIVIDE(RevenueGrowth, PreviousMonthRevenue, 0)
  ```
* **Description**: Computes the percentage change in monthly sales. Uses local variables (`VAR`) to cache calculations, improving performance and readability.

---

## 🎯 Price Parameter Simulation (What-If Analysis)

### 1. Selected Price Adjustment %
* **Syntax**:
  ```dax
  Price Adjustment Selection = 
  SELECTEDVALUE(
      'Price Adjustment'[Price Adjustment %],
      0.00
  )
  ```
* **Description**: Returns the value selected by the user on the pricing slider/parameter. If no selection is made, defaults to 0% adjustment.

### 2. Adjusted Revenue
* **Syntax**:
  ```dax
  Adjusted Revenue = 
  SUMX(
      FactSales,
      FactSales[OrderQuantity] * (RELATED(DimProduct[ProductPrice]) * (1 + [Price Adjustment Selection]))
  )
  ```
* **Description**: Simulates the revenue amount if product prices are adjusted by the user-selected percentage slider.
