# Finance Analysis Dashboard

A Power BI dashboard analyzing financial transaction activity — revenue, fees, tax, and transaction volume — with year-over-year comparisons across every core KPI, built on a financial transactions dataset with customer and calendar dimensions.

## Dashboard Pages

| Page | Purpose |
|---|---|
| **Overview Analysis** | Revenue, fees, tax, and transaction KPIs with YoY change, plus breakdowns by gender, transaction status, customer segment, state, and a dynamic monthly trend |
| **Transactions** | Focused transaction-level KPI view — Total Amount, Total Transactions, Total Fees, Total Tax, and Avg Transaction Value, each with YoY % |

## Data Model

Star schema with one fact table and supporting lookup/date/measure tables:

- **finance_transactions_data** (fact) — `transaction_id`, `amount`, `fee_amount`, `tax_amount`, `merchant_category`, `transaction_status`, `transaction_type`
- **customers_lookup** — `gender`, `occupation`, `customer_segment`, `state`
- **Calendar Table** — `Date`, `Year`, `Month` — marked as a Date Table, drives all year-over-year comparisons
- **Measure_Table** — dedicated home for all DAX measures
- **Dynamic Metric** — field parameter table (`Dynamic Metric`, `Dynamic Metric Fields`) letting users switch which measure the trend chart plots

## Report Visuals

**Overview Analysis**
- KPI cards — Total Amount, Total Transactions, Total Fees, Total Tax, Avg Transaction Value (each with YoY %)
- Donut charts — Total Amount by Gender × Transaction Status; Total Amount by Transaction Status
- Bar charts — Total Amount by Customer Segment; Total Amount by State
- Area chart — monthly trend of a dynamically-selected metric (via field parameter)
- Table — Total Amount, Total Fees, Total Tax, Total Transactions by Transaction Type
- Slicers — Merchant Category, Year, Occupation, Dynamic Metric

**Transactions**
- KPI cards — Total Amount, Total Transactions, Total Fees, Total Tax, Avg Transaction Value (each with YoY %)

## Key DAX Techniques Used

- **Year-over-year comparison** — `SAMEPERIODLASTYEAR` computes a prior-year figure for every core KPI (`PY Amount`, `PY Fees`, `PY Tax`, `PY Transactions`, `PY Avg Transaction Value`), which is then differenced and divided to produce matching YoY and YoY % measures.
- **Field parameters** — the `Dynamic Metric` calculated table uses `NAMEOF()` so a single slicer can swap which measure the trend chart plots (Total Amount, Total Fees, Total Tax, or Avg Transaction Value), without duplicating the visual per metric.
- **Safe division** — every ratio measure uses `DIVIDE()` with an explicit `0` fallback to avoid divide-by-zero errors when a prior-year period has no data.
- **Distinct counting** — `Total Transactions` uses `DISTINCTCOUNT` on `transaction_id` rather than counting rows, so duplicate line items don't inflate the transaction count.

See [`docs/dax-measures.md`](./docs/dax-measures.md) for the full measure list with formulas.

## Tech Stack

- Power BI Desktop
- DAX
- Field parameters
- Date Table / time intelligence

## File

- [`Finance_Analysis.pbix`](./Finance_Analysis.pbix) — open in Power BI Desktop to explore the live model and report

## Screenshots

![Overview Analysis](./screenshots/overview-analysis.png)
![Transactions](./screenshots/transactions.png)
