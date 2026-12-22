# Data Dictionary

This document describes the columns present in the two supplied CSV files. Field meanings are interpreted from their names and values; no separate source-system specification was provided.

## `finance_transactions.csv`

**Grain:** one row per supplied transaction record. The file contains 50,069 rows and 15 columns.

| Column | Description |
|---|---|
| `transaction_id` | Identifier assigned to a transaction. The source contains 69 IDs that appear more than once; see the project review. |
| `transaction_date` | Date associated with the transaction, supplied as `DD-MM-YYYY`. |
| `account_id` | Identifier of the account associated with the transaction. |
| `customer_id` | Customer key used to connect a transaction to `customers.csv`. |
| `transaction_type` | Transaction classification, such as Transfer, Deposit, Withdrawal, Loan EMI or Card Payment. |
| `channel` | Channel through which the transaction is recorded, such as Branch, UPI, ATM, POS or Mobile App. |
| `merchant_category` | Category associated with the transaction, such as Groceries, Rent, Utilities or Travel. |
| `amount` | Transaction amount. Nine records contain a negative amount. |
| `fee_amount` | Fee associated with the transaction. 24 records are blank. |
| `tax_amount` | Tax amount associated with the transaction. |
| `currency` | Currency code supplied with the amount. Values include `INR`, `inr` and `inR`. |
| `transaction_status` | Status recorded for the transaction: Success, Failed or Pending. |
| `is_fraud` | Fraud indicator supplied as Yes/No. This field is available in the CSV; it is not used by the visible report visuals reviewed. |
| `risk_score` | Numeric risk score supplied in the range 1–100. Its business definition and scoring methodology were not included. |
| `reference_no` | Reference number associated with the transaction. It repeats alongside the duplicated transaction IDs. |

### Observed transaction values

- Date range: 1 January 2023 to 30 April 2026.
- Status counts: 42,930 Success; 5,103 Failed; 2,036 Pending.
- Fraud flag counts: 49,437 No; 632 Yes.
- Transaction types: 10 distinct source labels.
- Merchant categories: 14 distinct source labels.
- Currency strings: 49,464 `INR`; 604 `inr`; 1 `inR`.

The status and fraud counts describe the rows as supplied, including duplicate records. They should not be treated as deduplicated transaction counts.

## `customers.csv`

**Grain:** one row per customer. The file contains 5,000 rows and 11 columns.

| Column | Description |
|---|---|
| `customer_id` | Unique customer identifier in the supplied file. |
| `fisrt_name` | First-name field. The spelling `fisrt_name` is retained exactly as it appears in the source CSV. |
| `second_name` | Second-name field. |
| `gender` | Gender value supplied for the customer. |
| `date_of_birth` | Date of birth, supplied as `DD-MM-YYYY`. |
| `city` | Customer city. |
| `state` | Customer state or territory. |
| `occupation` | Occupation classification. |
| `customer_segment` | Customer segment, such as Retail, Premium, SME, Corporate or Wealth. |
| `annual_income` | Annual-income value. The source file does not specify a separate unit or currency description for this field. |
| `join_date` | Customer join date, supplied as `DD-MM-YYYY`. |

### Observed customer values

- 5,000 unique customer IDs; no duplicate customer rows were identified.
- 20 cities and 13 states/territories.
- 6 occupation labels and 5 customer-segment labels.
- Customer join-date range: 1 January 2018 to 20 March 2026.
- The 3,983 distinct customer IDs present in the transaction file all match a customer ID in this file.

## Join key

`finance_transactions.customer_id` corresponds to `customers.customer_id`. Every distinct customer ID found in the transaction file matched a record in the customer file during profiling. The transaction file does not use all 5,000 customer records.

## Date handling

The transaction date, date of birth and join date columns are stored as text in `DD-MM-YYYY` format in the CSV files. Convert them explicitly to date values during refresh rather than relying on automatic locale detection.
