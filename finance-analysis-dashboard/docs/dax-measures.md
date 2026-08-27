# DAX Measures — Finance Analysis Dashboard

All measures live in `Measure_Table`. Extracted directly from the model.

## Core Measures
```DAX
Total Amount = SUM(finance_transactions_data[amount])
Total Fees = SUM(finance_transactions_data[fee_amount])
Total Tax = SUM(finance_transactions_data[tax_amount])
Total Transactions = DISTINCTCOUNT(finance_transactions_data[transaction_id])
Avg Transaction Value = AVERAGE(finance_transactions_data[amount])
Dashboard Title = "Financial Analysis"
```

## Prior-Year Measures (Time Intelligence)
*(requires `Calendar Table` marked as a Date Table, related to `finance_transactions_data`)*
```DAX
PY Amount = CALCULATE([Total Amount], SAMEPERIODLASTYEAR('Calendar Table'[Date]))
PY Avg Transaction Value = CALCULATE([Avg Transaction Value], SAMEPERIODLASTYEAR('Calendar Table'[Date]))
PY Fees = CALCULATE([Total Fees], SAMEPERIODLASTYEAR('Calendar Table'[Date]))
PY Tax = CALCULATE([Total Tax], SAMEPERIODLASTYEAR('Calendar Table'[Date]))
PY Transactions = CALCULATE([Total Transactions], SAMEPERIODLASTYEAR('Calendar Table'[Date]))
```

## Year-over-Year Measures
```DAX
YoY = [Total Amount] - [PY Amount]
YoY % = DIVIDE([YoY], [PY Amount], 0)

YoY Transactions = [Total Transactions] - [PY Transactions]
YoY % Transaction = DIVIDE([YoY Transactions], [PY Transactions], 0)

YoY Fees = [Total Fees] - [PY Fees]
YoY % Fees = DIVIDE([YoY Fees], [PY Fees], 0)

YoY Tax = [Total Tax] - [PY Tax]
YoY Tax % = DIVIDE([YoY Tax], [PY Tax], 0)

YoY Avg Transaction Value = [Avg Transaction Value] - [PY Avg Transaction Value]
YoY % Avg Transaction Value = DIVIDE([YoY Avg Transaction Value], [PY Avg Transaction Value], 0)
```
> Every ratio measure uses `DIVIDE()` with an explicit `0` fallback, so any period with no prior-year data returns `0` instead of an error.

## Field Parameter — Dynamic Metric Switcher
```DAX
Dynamic Metric = {
    ("Total Amount", NAMEOF('Measure_Table'[Total Amount]), 0),
    ("Total Fees", NAMEOF('Measure_Table'[Total Fees]), 1),
    ("Total Tax", NAMEOF('Measure_Table'[Total Tax]), 2),
    ("Avg Transaction Value", NAMEOF('Measure_Table'[Avg Transaction Value]), 3)
}
```
> `Dynamic Metric` is a calculated field-parameter table, not a physical measure. Each row pairs a display label with `NAMEOF()` on the target measure and a sort order. A single slicer bound to this table lets the Overview Analysis area chart swap between Total Amount, Total Fees, Total Tax, and Avg Transaction Value at runtime — without building four separate visuals.
