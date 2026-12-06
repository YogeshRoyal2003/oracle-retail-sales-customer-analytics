# Star Schema Design — Retail Sales & Customer Analytics

## 1. Overview

A star schema was designed to support analytical reporting on retail transactions.

The model contains one central fact table connected to three dimension tables.

The fact table stores measurable transaction information, while the dimension tables store descriptive information used to analyze sales.

## 2. Database Tables

### Fact Table

FACT_SALES

Stores transaction-level sales records.

Measures include:

- Quantity
- Unit price
- Line revenue

Foreign keys connect the fact table to the customer, product, and country dimensions.

### Dimension Tables

DIM_CUSTOMER

Stores customer identifiers and their corresponding surrogate keys.

DIM_PRODUCT

Stores stock codes, product descriptions, and surrogate keys.

DIM_COUNTRY

Stores country names and surrogate keys.

## 3. Relationships

The fact table contains the following relationships:

| Fact Table Column | Dimension Table | Referenced Column |
|---|---|---|
| CUSTOMER_KEY | DIM_CUSTOMER | CUSTOMER_KEY |
| PRODUCT_KEY | DIM_PRODUCT | PRODUCT_KEY |
| COUNTRY_KEY | DIM_COUNTRY | COUNTRY_KEY |

Each dimension uses a surrogate primary key.

## 4. Why a Star Schema Was Used

The star schema was selected because it simplifies analytical queries and reporting.

Benefits include:

- Easier joins between transaction data and descriptive dimensions.
- Clear separation of measurable facts and descriptive attributes.
- Better organization for business reporting.
- Reusable dimension tables across analytical queries.

## 5. Data Loading Approach

1. The cleaned transaction data was used as the source for dimension loading.
2. Distinct customer identifiers were inserted into DIM_CUSTOMER.
3. Distinct stock codes were inserted into DIM_PRODUCT.
4. Distinct country names were inserted into DIM_COUNTRY.
5. UNKNOWN members were created in each dimension.
6. FACT_SALES was populated using dimension surrogate keys.
7. Exact duplicate occurrences were removed during fact-table loading.

## 6. Unknown Dimension Members

An UNKNOWN member was created to handle missing dimension values.

This prevents missing customer, product, or country identifiers from causing otherwise usable transaction records to be discarded during the fact load.

## 7. Fact Table Validation

The final fact table contained 225,841 records.

The total valid sales revenue recorded was 4,663,255.69.

The fact table was joined to all three dimensions to verify that transaction records could be analyzed using customer, product, and country attributes.

## 8. Example Analytical Query

```sql
SELECT
    C.CUSTOMER_ID,
    P.STOCK_CODE,
    P.DESCRIPTION,
    R.COUNTRY_NAME,
    SUM(F.QUANTITY) AS TOTAL_QUANTITY,
    ROUND(SUM(F.LINE_REVENUE), 2) AS TOTAL_REVENUE
FROM FACT_SALES F
JOIN DIM_CUSTOMER C
    ON F.CUSTOMER_KEY = C.CUSTOMER_KEY
JOIN DIM_PRODUCT P
    ON F.PRODUCT_KEY = P.PRODUCT_KEY
JOIN DIM_COUNTRY R
    ON F.COUNTRY_KEY = R.COUNTRY_KEY
WHERE F.IS_CANCELLED = 'N'
  AND F.PRICE_STATUS = 'VALID'
  AND F.QUANTITY_STATUS = 'VALID'
GROUP BY
    C.CUSTOMER_ID,
    P.STOCK_CODE,
    P.DESCRIPTION,
    R.COUNTRY_NAME;
```

## 9. Model Summary

The star schema provides a structured analytical model for investigating retail sales performance, customer behavior, product revenue, and country-wise sales trends.