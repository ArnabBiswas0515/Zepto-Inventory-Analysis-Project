# Zepto-Inventory-Analysis-Project

# Zepto Inventory Analysis | PostgreSQL

## Project Overview

This project focuses on analyzing Zepto's e-commerce inventory dataset using **PostgreSQL**. The objective is to explore product-level data, clean inconsistencies, analyze inventory performance, and extract meaningful business insights using SQL.

The dataset was sourced from Kaggle and contains information about product categories, MRP, discounts, selling prices, available quantities, product weights, and stock availability.

Through this project, I applied practical SQL concepts to answer real-world business questions related to inventory management, pricing strategies, discount patterns, and product availability.

## Objectives

- Perform exploratory data analysis (EDA) using SQL.
- Identify and handle data quality issues.
- Analyze product pricing and discount patterns.
- Evaluate category-wise inventory value and stock distribution.
- Identify potential opportunities for better inventory and pricing decisions.
- Extract actionable business insights from raw data.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| PostgreSQL | Database management and analysis |
| SQL | Data exploration, cleaning, and querying |
| Kaggle | Dataset source |

## Dataset Description

The dataset contains product-level inventory information with the following columns:

| Column | Description |
|---|---|
| sku_id | Unique product identifier |
| category | Product category |
| name | Product name |
| mrp | Maximum Retail Price |
| discountPercent | Discount percentage |
| availableQuantity | Available inventory quantity |
| discountedSellingPrice | Selling price after discount |
| weightInGms | Product weight in grams |
| outOfStock | Indicates stock availability |
| quantity | Product quantity field |

## Project Workflow

### 1. Data Exploration

Performed initial exploration to understand the structure and quality of the dataset.

Key activities:
- Checked the total number of records.
- Examined sample product records.
- Identified missing or NULL values.
- Explored distinct product categories.
- Compared in-stock and out-of-stock products.
- Identified products appearing under multiple SKUs.

### 2. Data Cleaning

Performed data cleaning to improve data consistency and reliability.

Key activities:
- Identified products with missing values.
- Detected records with zero MRP or selling prices.
- Removed records with invalid zero MRP.
- Converted MRP and discounted selling prices from paise to Indian Rupees (INR).

### 3. Data Analysis & Business Insights

## Business Insights

- Identified the top 10 best-value products based on discount percentage.
- Identified high-MRP products that are currently out of stock.
- Estimated potential inventory revenue for each product category.
- Filtered premium products (MRP > ₹500) offering discounts below 10%.
- Ranked the top 5 categories offering the highest average discounts.
- Calculated price per gram to identify value-for-money products.
- Segmented products into Low, Medium, and Bulk categories based on weight.
- Measured total inventory weight across product categories.

## SQL Concepts Applied

This project demonstrates practical applications of:

- CREATE TABLE
- SELECT and DISTINCT
- WHERE and ORDER BY
- GROUP BY and HAVING
- Aggregate Functions (COUNT, SUM, AVG)
- CASE Statements
- ROUND()
- LIMIT
- UPDATE and DELETE
- NULL Value Handling
- Data Type Selection
- Data Cleaning and Transformation

## Key Business Applications

The analysis helps support business decisions in the following areas:

- **Inventory Management:** Identify high-value products that are out of stock.
- **Pricing Strategy:** Understand discount patterns and product pricing.
- **Product Value Analysis:** Compare products based on price per gram.
- **Category Performance:** Evaluate category-wise discount and inventory value.
- **Stock Planning:** Understand inventory weight distribution across categories.
- **Promotional Strategy:** Identify categories offering higher average discounts.

## How to Run This Project

1. Clone this repository:

```bash
git clone https://github.com/ArnabBiswas0515/Zepto-Inventory-Analysis-Project.git
```

2. Open PostgreSQL using pgAdmin or your preferred SQL client.

3. Create a database:

```sql
CREATE DATABASE zepto_inventory;
```

4. Connect to the newly created database.

5. Import the CSV file (`zepto_v2_utf8.csv`) into PostgreSQL.

6. Open and execute the SQL script:

```text
Zepto Inventory Analysis.sql
```

7. Execute the queries to explore the dataset and reproduce the analysis.

**Note:** The SQL script creates the table and contains data exploration, cleaning, and analysis queries. Ensure the CSV is imported into the expected table structure before executing the full script. Run the cleaning operations only once on a fresh dataset to avoid repeated transformations.

## Conclusion

This project provided hands-on experience in using PostgreSQL to solve practical e-commerce inventory and pricing problems.

By combining data exploration, data cleaning, and analytical SQL queries, I transformed raw inventory data into meaningful business metrics that can help businesses understand product availability, pricing strategies, discount distribution, and inventory value.

It strengthened my understanding of SQL and demonstrated how database analysis can support data-driven business decisions.

## Author

**Arnab Biswas**

GitHub: [ArnabBiswas0515](https://github.com/ArnabBiswas0515)

Project Repository: [Zepto Inventory Analysis](https://github.com/ArnabBiswas0515/Zepto-Inventory-Analysis-Project)

---
