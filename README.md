# oracle-retail-sales-customer-analytics
End-to-end retail sales and customer analytics project using Oracle SQL, data cleaning, star schema design, and advanced analytical queries.


# Retail Sales & Customer Analytics using Oracle SQL

## 1. Project Overview

This project analyzes retail transaction data to identify sales trends, customer purchasing behavior, product performance, and country-wise revenue.

The project uses Oracle Database 26ai and SQL to perform data profiling, data cleaning, dimensional modeling, and business analysis.

## 2. Business Objectives

- Analyze overall sales performance and revenue.
- Identify the highest-revenue products.
- Understand customer purchasing behavior.
- Compare revenue across countries.
- Analyze monthly sales trends.
- Identify cancelled transactions and data-quality issues.
- Segment customers based on their spending.

## 3. Tools and Technologies

- Oracle Database 26ai Free
- Oracle SQL Developer
- SQL
- Git
- GitHub

## 4. Dataset

- Source: Kaggle retail transaction dataset
- Original imported records: 228,122
- Source columns include invoice number, stock code, product description, quantity, invoice date, unit price, customer ID, and country.

See `dataset/dataset_source.md` for the dataset reference and source details.

## 5. Project Workflow

1. Imported the source CSV into an Oracle staging table.
2. Profiled the data to identify missing values, invalid prices, and duplicate records.
3. Created a cleaned transaction table using SQL transformations.
4. Designed a star schema with customer, product, and country dimensions.
5. Created and populated the sales fact table.
6. Executed business analysis queries.
7. Applied advanced Oracle SQL techniques for analytical reporting.

## 6. Data Quality Findings

| Finding | Result |
|---|---:|
| Source records | 228,122 |
| Missing customer IDs | 59,473 |
| Non-positive price records | 419 |
| Exact duplicate groups | 2,104 |
| Records belonging to duplicate groups | 4,385 |
| Extra duplicate occurrences | 2,281 |
| Fact table records after exact deduplication | 225,841 |

Missing customer records were retained and mapped to an unknown customer dimension member. Cancelled and invalid transactions were flagged rather than silently removed.

## 7. Data Model

The project uses a star schema.

**Fact table:** `FACT_SALES`

**Dimension tables:**
- `DIM_CUSTOMER`
- `DIM_PRODUCT`
- `DIM_COUNTRY`

The fact table stores transaction-level measures and foreign keys to the dimensions.

## 8. SQL Concepts Demonstrated

- SELECT, WHERE, ORDER BY
- GROUP BY and HAVING
- INNER JOIN
- Common Table Expressions (CTEs)
- Subqueries
- CASE expressions
- Aggregate functions
- ROW_NUMBER, RANK, and DENSE_RANK
- LAG and LEAD
- Analytic/window functions
- Date functions
- EXISTS and NOT EXISTS
- Views

## 9. Initial Business Findings

- Highest-revenue country reported: United Kingdom
- Highest-revenue product reported: Stock code 23843
- Total valid revenue: 4,663,255.69

Monthly revenue findings are pending date validation.

## 10. Repository Structure

- `sql/` – SQL scripts for profiling, cleaning, schema creation, and analysis.
- `dataset/` – Dataset source information.
- `documentation/` – Data dictionary, cleaning decisions, and schema explanation.
- `screenshots/` – Evidence of database execution and analytical results.

## 11. How to Use This Project

1. Obtain the dataset using the source reference in `dataset/dataset_source.md`.
2. Create the Oracle schema and staging table.
3. Execute the SQL scripts in numerical order.
4. Review the business analysis queries and results.

The scripts are designed for Oracle Database. Adjust schema and file-import settings as needed for your environment.

## 12. Future Enhancements

- Build a sales performance dashboard.
- Add customer retention and cohort analysis.
- Add time-series reporting.
- Improve analytical reporting with additional window functions.



## Database Structure

![Database Tables](screenshots/01_database_tables.png)

## Data Profiling

![Data Profiling Results](screenshots/02_data_profiling.png)

## Star Schema

![Star Schema](screenshots/star_schema.png)

## Star Schema Join

![Star Schema Join](screenshots/04_star_schema_join.png)

## Business Analysis

![Country Revenue](screenshots/05_country_wise_revenue.png)

![Top Products](screenshots/06_top_products.png)