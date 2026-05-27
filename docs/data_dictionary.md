# 📖 Data Dictionary

This document details the tables, columns, data types, and business descriptions for the AdventureWorks Sales Analytics database schema.

---

## 📊 Fact Tables

### 1. `FactSales`
Stores transaction-level sales data.

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `OrderDate` | Date | Date when the purchase order was placed. |
| `StockDate` | Date | Date when the item was checked out of inventory. |
| `ShipDate` | Date | Date when the order was shipped to the customer. |
| `CustomerKey` | Integer | Foreign key linking to the `DimCustomer` table. |
| `ProductKey` | Integer | Foreign key linking to the `DimProduct` table. |
| `TerritoryKey` | Integer | Foreign key linking to the `DimTerritory` table. |
| `OrderNumber` | String | Unique identifier for the sales order invoice. |
| `OrderLineItem` | Integer | Line number within the invoice (for multi-item orders). |
| `OrderQuantity` | Integer | Quantity of the product purchased in the order. |

### 2. `FactReturns`
Stores product return events.

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `ReturnDate` | Date | Date when the returned product was processed. |
| `TerritoryKey` | Integer | Foreign key linking to the `DimTerritory` table. |
| `ProductKey` | Integer | Foreign key linking to the `DimProduct` table. |
| `ReturnQuantity` | Integer | Number of units returned. |

---

## 🗂️ Dimension Tables

### 1. `DimCustomer`
Contains demographic and contact profiles for registered customers.

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `CustomerKey` | Integer | Primary key uniquely identifying each customer. |
| `CustomerPrefix` | String | Salutation (Mr., Mrs., Ms., etc.). |
| `FirstName` | String | Customer's first name. |
| `LastName` | String | Customer's last name. |
| `BirthDate` | Date | Customer's date of birth. |
| `MaritalStatus` | String | Marital status code (M = Married, S = Single). |
| `Gender` | String | Gender (M = Male, F = Female). |
| `EmailAddress` | String | Primary email address. |
| `AnnualIncome` | Decimal | Est. annual household income in USD. |
| `TotalChildren` | Integer | Number of children. |
| `EducationLevel` | String | Customer's highest completed level of education. |
| `Occupation` | String | Customer's occupational category. |
| `HomeOwner` | Boolean | Identifies if the customer owns their residence (Y/N). |

### 2. `DimProduct`
Contains descriptive specifications for each SKU.

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `ProductKey` | Integer | Primary key uniquely identifying each product SKU. |
| `ProductSKU` | String | Unique manufacturer SKU code. |
| `ProductName` | String | Display name of the product. |
| `ProductSubcategoryKey` | Integer | Links to subcategory properties. |
| `ProductCost` | Decimal | Unit cost of manufacturing/procuring the item. |
| `ProductPrice` | Decimal | Unit retail price charged to customers. |

### 3. `DimTerritory`
Contains geographic regional levels.

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `SalesTerritoryKey` | Integer | Primary key identifying the regional market. |
| `Region` | String | State/Regional territory (e.g., Northwest, Southwest). |
| `Country` | String | Country designation (e.g., United States, France). |
| `Group` | String | Continental territory group (e.g., North America, Europe). |

### 4. `DimDate` (Calendar)
Engineered Date Dimension for complex Time Intelligence logic.

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `Date` | Date | Unique Date primary key. |
| `DayOfWeek` | Integer | Day of week integer (1 - 7). |
| `DayName` | String | Day name (Monday, Tuesday, etc.). |
| `DayOfMonth` | Integer | Calendar day of month (1 - 31). |
| `DayOfYear` | Integer | Cumulative day count within the year (1 - 366). |
| `WeekOfYear` | Integer | Calendar week index (1 - 53). |
| `MonthName` | String | Calendar month name (January, February, etc.). |
| `MonthNumberOfYear` | Integer | Month numerical index (1 - 12). |
| `Quarter` | String | Fiscal calendar quarter (Q1, Q2, Q3, Q4). |
| `Year` | Integer | Calendar year. |
