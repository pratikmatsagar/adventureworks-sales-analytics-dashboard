# 📊 AdventureWorks Sales Dataset

This folder serves as a placeholder for the raw or cleaned datasets used in the **AdventureWorks Sales Analytics Dashboard** project.

## 📌 Dataset Overview

The dataset represents transactional, product, customer, and regional data of a hypothetical global bicycle manufacturing and distribution company, **AdventureWorks**. It is a standard, widely recognized dataset provided by Microsoft for demonstrating business intelligence and data warehousing concepts.

## 🗂️ Data Sources & Files
To replicate this project, the following files should be loaded into the model:
- `AdventureWorks_Sales_2015.csv` / `2016.csv` / `2017.csv` — Fact table containing transactional sales data (Order dates, stock dates, customer keys, product keys, order numbers, quantities).
- `AdventureWorks_Products.csv` — Dimension table containing product details (Product Key, Name, SKU, cost, price, description, category, subcategory).
- `AdventureWorks_Customers.csv` — Dimension table with customer profiles (Customer Key, Name, Email, Gender, Income, Education, Marital Status).
- `AdventureWorks_Territories.csv` — Dimension table mapping sales regions (Sales Territory Key, Region, Country, Group).
- `AdventureWorks_Calendar.csv` — Date dimension table for Time Intelligence operations.
- `AdventureWorks_Product_Categories.csv` & `AdventureWorks_Product_Subcategories.csv` — Snowflake schemas linked to products.
- `AdventureWorks_Returns.csv` — Returns tracking table (Return Date, Territory Key, Product Key, Return Quantity).

## ⚡ ETL & Data Cleaning (Power Query)
The raw CSV files were imported and transformed using **Power Query** inside Power BI. Key transformations include:
1. **Data Type Correction**: Standardized dates, currencies, and integer fields.
2. **Text Standardization**: Standardized customer names, locations, and category descriptions.
3. **Conditional Columns**: Created columns such as age brackets, income tiers, and custom product groupings.
4. **Data Deduplication**: Removed duplicate customer profiles and verified uniqueness of keys.
5. **Data Enrichment**: Extracted domain extensions from email addresses for domain analysis.
