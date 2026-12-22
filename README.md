# DataVista — Financial Analysis Dashboard

An interactive Power BI report for exploring banking-style transaction activity and customer profiles. The report brings transaction KPIs, year-over-year measures, monthly movement, customer breakdowns and transaction-level records into one place.

**Built with:** Microsoft Power BI Desktop, DAX, CSV datasets  
**Data included:** 50,069 transaction records and 5,000 customer records  
**Report pages:** Overview Analysis and Transactions

<img width="1302" height="731" alt="Overview_Analysis" src="https://github.com/user-attachments/assets/22f265b4-6470-4e5e-8e35-dad7ae4053fa" />
<img width="1302" height="731" alt="Transactions" src="https://github.com/user-attachments/assets/df358681-988f-47e7-9ff0-2250df312029" />

## What the dashboard covers
[Open the Power BI report](dashboard/Financial_Analysis_Dashboard.pbix) · [Transaction dataset](data/finance_transactions.csv) · [Customer dataset](data/customers.csv)

### 1. Overview Analysis

The overview page brings together the main performance measures and customer/transaction breakdowns:

- KPI measures for Total Amount, Total Transactions, Average Transaction Value, Total Fees and Total Taxes.
- Year-over-year measures for amount, transaction count, average transaction value, fees and taxes.
- A monthly transaction-amount trend.
- Transaction amount by status.
- Transaction amount by customer segment.
- Transaction amount by state and gender.
- A transaction-type analysis table with amount, fees, taxes and transaction count.
- Year, occupation, merchant category and dynamic-metric selectors.

### 2. Transactions

The transaction page provides a detailed record-level view with transaction ID, customer name, transaction date, transaction type, status, gender, customer segment, state, amount, fees and taxes. It includes selectors for year, dynamic metric, occupation and merchant category.

## Key measures in the report

The Power BI model includes the following measures:

| Measure | Purpose |
|---|---|
| Total Amount | Aggregated transaction amount |
| Total Transactions | Transaction-count KPI |
| Avg Transaction Value | Average transaction value |
| Total Fees | Aggregated fee amount |
| Total Taxes | Aggregated tax amount |
| YoY % Amount | Year-over-year change in amount |
| YoY % Transactions | Year-over-year change in transaction count |
| YoY % Avg Transaction | Year-over-year change in average transaction value |
| YoY % Total Fees | Year-over-year change in fees |
| YoY % Total Taxes | Year-over-year change in taxes |
| Selected Dynamic Metric | Measure selected through the dynamic-metric control |
| Selected Year | Selected reporting year |

These are the measure names referenced by the report visuals. The project notes describe data-quality checks and interpretation limits separately; they do not assume that the source data has already been cleaned.

## Data included

### `finance_transactions.csv`

50,069 rows and 15 columns covering transaction identifiers, dates, account/customer references, transaction type, channel, merchant category, amount, fee, tax, currency, status, fraud flag, risk score and reference number.

The transaction dates run from **1 January 2023 to 30 April 2026**. The source date strings use `DD-MM-YYYY` format.

### `customers.csv`

5,000 rows and 11 columns containing customer IDs, name fields, gender, date of birth, city, state, occupation, customer segment, annual income and join date.

All customer IDs referenced by the transaction file are present in the customer file. The transaction data references 3,983 distinct customers.

## Open and refresh the report

1. Download or clone this repository.
2. Open `dashboard/Financial_Analysis_Dashboard.pbix` in Power BI Desktop.
3. The report contains its imported model data, so open the file first to explore the report as saved.
4. To refresh from the CSV files in this repository, open **Transform data** or **Data source settings** in Power BI Desktop and point the transaction and customer queries to the two files in the `data` folder.
5. Select **Refresh** and check that the date and customer fields load with the expected data types.

The CSVs use day-month-year date strings. Check the locale/date interpretation in Power Query if dates appear incorrectly after changing the source path.

## Repository layout

```text
DataVista-Financial-Analysis-Dashboard/
├── README.md
├── dashboard/
│   └── Financial_Analysis_Dashboard.pbix
│   └── Financial_Analysis_Dashboard.pdf
├── data/
│   ├── finance_transactions.csv
│   └── customers.csv
└── images/
    ├── DataVista_Logo.png
    ├── Overview_Analysis.png
    └── Transactions.png
```

## Skills demonstrated

- Power BI report development and interactive dashboard design
- DAX measures and year-over-year KPI reporting
- Transaction and customer data modelling
- Data profiling and quality assessment
- KPI selection and business-focused visual reporting
- Documentation of analytical assumptions and limitations

## Project files

- [Power BI report](dashboard/Financial_Analysis_Dashboard.pbix)
- [Transaction data](data/finance_transactions.csv)
- [Customer data](data/customers.csv)
