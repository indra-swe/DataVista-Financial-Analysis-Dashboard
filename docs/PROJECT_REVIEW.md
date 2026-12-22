# Project Review and Data-Quality Findings

## Project scope

DataVista is a Power BI dashboard for banking-style transaction and customer analysis. It is focused on transaction activity and customer breakdowns; it is not a financial-statement model covering an income statement, balance sheet or cash-flow statement.

The PBIX report contains two pages and references four model tables: `finance_transactions`, `customer_table`, `calender_table` and `Dynamic Metric`.

## Report inventory

### Overview Analysis

The page includes:

- KPI cards for Total Amount, Total Transactions, Avg Transaction Value, Total Fees and Total Taxes.
- Year-over-year measures for amount, transaction count, average transaction value, total fees and total taxes.
- A monthly area chart for the selected amount metric.
- Donut chart: Total Amount by Transaction Status.
- Bar chart: Total Amount by Customer Segment.
- Bar chart: Total Amount by State.
- Table: Transaction Type Analysis, including Total Amount, Total Fees, Total Taxes and Total Transactions.
- Donut chart: Total Amount by Gender.
- Selectors for Year, Dynamic Metric, Occupation and Merchant Category.

### Transactions

The page includes summary KPI cards and a transaction detail table with transaction ID, customer name, transaction date, transaction type, status, gender, customer segment, state, amount, fees and taxes. Its selectors cover Year, Dynamic Metric, Occupation and Merchant Category.

## Dataset profile

| Dataset | Rows | Columns | Notes |
|---|---:|---:|---|
| `finance_transactions.csv` | 50,069 | 15 | Transaction-level records dated 1 Jan 2023–30 Apr 2026 |
| `customers.csv` | 5,000 | 11 | Customer attributes and join dates |

The transaction data references 3,983 distinct customers. Every transaction customer ID matched a customer record in the supplied customer file.

## Findings that should be addressed or disclosed

### 1. Repeated transaction IDs

- 68 rows are exact duplicate rows across all columns.
- 69 distinct `transaction_id` values appear more than once.
- One repeated ID has two rows that differ in `fee_amount` (one blank and one populated); the other repeated IDs are represented by exact duplicate rows.

Do not remove rows solely on an assumption. Confirm the source's transaction-ID rules and resolve the fee discrepancy before deciding which record to retain. Until then, transaction totals can be affected if the report aggregates duplicate rows.

### 2. Missing fee values

`fee_amount` is blank in 24 transaction rows. The report includes a Total Fees measure, so document the handling of blank fees and decide whether the source should be corrected or blanks should remain missing.

### 3. Currency casing

The source has three text values for currency: `INR` (49,464 rows), `inr` (604 rows) and `inR` (1 row). Normalize casing before using currency as a grouping or filter field. No currency conversion or multi-currency treatment is included in the supplied project.

### 4. Inconsistent channel labels

The `channel` field includes `M@bile App` (765 rows) alongside `Mobile App` (6,344 rows). A small number of other values also contain leading or trailing spaces. Standardize labels before channel-level analysis. Channel is present in the transaction CSV but is not part of the visible visual set reviewed in the PBIX.

### 5. Partial final year

Transactions run through 30 April 2026. The 2026 period is incomplete; year-over-year comparisons should use matching date windows or clearly identify the partial-year period.

### 6. Negative transaction amounts

Nine transaction rows have a negative `amount`. Their business meaning is not documented in the source. Review whether they represent reversals, adjustments or another transaction convention before interpreting them.

### 7. Source naming and field definitions

The customer CSV column is named `fisrt_name`; that spelling is preserved in the source. The `risk_score` field ranges from 1 to 100, but no scoring definition is supplied. `annual_income` also has no explicitly documented unit or currency in the source.

## Additional analysis opportunities

These are possible next steps, not features claimed to exist in the current report:

- Add a fraud-flag and risk-score page, with clear definitions and a review of class imbalance.
- Add transaction-channel analysis after cleaning the channel labels.
- Add data-quality indicators for duplicate IDs, blank fees and invalid categories.
- Add currency normalization and, only where needed, a documented exchange-rate conversion process.
- Align year-over-year comparisons to equal date windows, especially for 2026.

## Publication checklist

1. Confirm that the customer records are synthetic, anonymized or authorized for public release. The file contains name fields, date of birth, location, occupation and annual-income values.
2. Confirm whether duplicate transaction IDs are intentional and resolve the one repeated ID with conflicting fee information.
3. Decide how missing fees should be represented and documented.
4. Normalize currency casing and channel labels if the report is refreshed from cleaned data.
5. Verify date parsing and report filter defaults in Power BI Desktop after moving the CSV files into the repository.
