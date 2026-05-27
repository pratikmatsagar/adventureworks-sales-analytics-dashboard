# 🏗️ Data Model Guide

This guide details the database design, table relationships, and modeling standards applied in the **AdventureWorks Sales Analytics** Power BI dashboard.

---

## 📌 Model Design: Star Schema

The relationship model in this project implements a **Star Schema** architecture, optimizing query performance and calculations.

```
       [ DimCustomer ] (1)
             │
             ▼ (*)
[ DimDate ] (1) ──► (*) [ FactSales ] (*) ◄── (1) [ DimTerritory ]
             ▲
             │ (*)
       [ FactReturns ] (*) ◄── (1) [ DimProduct ]
```

### Key Principles Applied:
- **Separation of Facts and Dimensions**: Transactional event data (`FactSales` and `FactReturns`) is stored in fact tables, while descriptive labels (`DimCustomer`, `DimProduct`, `DimTerritory`, `DimDate`) are separated into dimension tables.
- **Relationship Cardinality**: All active relationships are **One-to-Many (1:*)** from dimension to fact tables.
- **Cross-Filter Direction**: Filter direction is set to **Single** (flowing from the Dimension table to the Fact table). This prevents circular dependency paths, avoids performance degradation, and ensures clear filter context.

---

## 🔗 Relationships and Keys

| Source Table (Dimension) | Target Table (Fact) | Join Key | Relationship Type | Filter Direction |
| :--- | :--- | :--- | :--- | :--- |
| `DimCustomer` | `FactSales` | `CustomerKey` | 1:Many (1:*) | Single |
| `DimProduct` | `FactSales` | `ProductKey` | 1:Many (1:*) | Single |
| `DimProduct` | `FactReturns` | `ProductKey` | 1:Many (1:*) | Single |
| `DimTerritory` | `FactSales` | `TerritoryKey` | 1:Many (1:*) | Single |
| `DimTerritory` | `FactReturns` | `TerritoryKey` | 1:Many (1:*) | Single |
| `DimDate` (Calendar) | `FactSales` | `Date` (to `OrderDate`) | 1:Many (1:*) | Single |
| `DimDate` (Calendar) | `FactReturns` | `Date` (to `ReturnDate`) | 1:Many (1:*) | Single |

---

## 📅 Role-Playing Dimensions (Date Handling)

In the `FactSales` table, there are multiple date fields:
1. `OrderDate`
2. `StockDate`
3. `ShipDate`

To handle these without creating multiple date tables:
- The relationship between `DimDate[Date]` and `FactSales[OrderDate]` is set to **Active**. This acts as the default filter path for all reports (e.g., Monthly sales trends map to Order Date).
- The relationships with `StockDate` and `ShipDate` are kept **Inactive**.
- If calculations need to run against the Shipping date instead of the Order date, the DAX function `USERELATIONSHIP` is used within a `CALCULATE` function:
  ```dax
  Revenue by Ship Date = 
  CALCULATE(
      [Total Revenue],
      USERELATIONSHIP(FactSales[ShipDate], DimDate[Date])
  )
  ```
