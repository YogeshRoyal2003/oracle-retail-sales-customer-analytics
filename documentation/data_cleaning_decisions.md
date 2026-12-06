# Data Cleaning Decisions — Retail Sales & Customer Analytics

## 1. Objective

The objective of data cleaning was to improve the reliability and consistency of retail transaction data before performing business analysis.

The original staging data was preserved, and transformations were applied to a separate clean table.

## 2. Source Data Summary

| Metric | Result |
|---|---:|
| Original source records | 228,122 |
| Records with customer IDs | 168,649 |
| Records with missing customer IDs | 59,473 |
| Non-positive price records | 419 |
| Exact duplicate groups | 2,104 |
| Records belonging to duplicate groups | 4,385 |
| Extra duplicate occurrences | 2,281 |

## 3. Cleaning Decisions

### 3.1 Preserve the original staging data

The STG_ONLINE_RETAIL table was retained as the original imported dataset.

All cleaning and transformation operations were performed in CLEAN_ONLINE_RETAIL.

Reason: Preserving source data makes it possible to trace transformations and compare original and cleaned records.

### 3.2 Handle missing customer identifiers

A total of 59,473 records had missing customer IDs.

These records were not deleted.

Instead, missing customer identifiers were mapped to an UNKNOWN customer member in DIM_CUSTOMER.

Reason: A transaction can still contribute to overall sales analysis even when customer information is unavailable.

### 3.3 Handle missing product descriptions

Missing descriptions were retained rather than replaced with invented product names.

Reason: Product descriptions should reflect source information. Inventing descriptions would introduce unreliable data.

### 3.4 Validate unit prices

A total of 419 records had non-positive unit prices.

These records were flagged using PRICE_STATUS.

Records with non-positive or invalid prices were excluded from valid revenue calculations.

Reason: Such records should not inflate or distort valid sales revenue.

### 3.5 Identify cancelled transactions

Transactions were classified using the invoice cancellation indicator.

Cancelled records were retained in the fact table and marked using IS_CANCELLED.

Reason: Retaining cancellation information makes it possible to analyze cancellations separately from valid sales.

### 3.6 Validate quantities

Quantity values were converted to numeric values and checked for invalid, negative, and zero quantities.

No negative quantities were identified during the initial source profiling.

The QUANTITY_STATUS column records the validation result.

### 3.7 Handle exact duplicates

Initial profiling identified:

- 2,104 duplicate groups.
- 4,385 records belonging to duplicate groups.
- 2,281 additional duplicate occurrences.

The original and cleaned transaction data retained the duplicate occurrences for traceability.

During fact-table loading, ROW_NUMBER() was used to retain one record from each exact duplicate group.

The resulting fact table contained 225,841 records.

Reason: Exact duplicate occurrences can distort transaction counts and revenue calculations if they are loaded multiple times.

## 4. Revenue Calculation Rule

Valid sales revenue was calculated only when:

- IS_CANCELLED = 'N'
- PRICE_STATUS = 'VALID'
- QUANTITY_STATUS = 'VALID'

Revenue for other records was stored as NULL in the fact table.

This prevents cancelled and invalid transactions from being included in valid revenue reporting.

## 5. Data Quality Outcome

The cleaning process created a standardized transaction table and prepared the data for dimensional modeling.

The final fact table contains 225,841 records after exact duplicate occurrences were removed during fact loading.

The original staging data remains available for comparison and auditing.