# DAX Measures — Retail Sales Intelligence Dashboard

All measures live in `Measure_Table`. Extracted directly from the model.

## Core Volume Measures
```DAX
Quantity Sold = SUM(Sales_Data[OrderQuantity])
Return Quantity = SUM(Returns_Data[ReturnQuantity])
Total Returns = COUNT(Returns_Data[ReturnQuantity])
Total Orders = DISTINCTCOUNT(Sales_Data[OrderNumber])
Total Customers = DISTINCTCOUNT(Sales_Data[CustomerKey])
Average Retail Price = AVERAGE(Product_Lookup[ProductPrice])
```

## Revenue, Cost & Profit
```DAX
Total Revenue = SUMX(Sales_Data, Sales_Data[OrderQuantity] * Sales_Data[RetailPrice])

Total Cost = SUMX(Sales_Data, Sales_Data[OrderQuantity] * RELATED(Product_Lookup[ProductCost]))

Total Profit = [Total Revenue] - [Total Cost]

Avg Revenue Per Customer = DIVIDE([Total Revenue], [Total Customers])
```

## Return Rate Analysis
```DAX
Return rate = [Return Quantity] / [Quantity Sold]

Bike Sales = CALCULATE([Quantity Sold], Product_Categories_Lookup[CategoryName] = "Bikes")
Bike Returns = CALCULATE([Total Returns], Product_Categories_Lookup[CategoryName] = "Bikes")
Bike Return rate = CALCULATE([Return rate], Product_Categories_Lookup[CategoryName] = "Bikes")
```

## Segment / Behavioral Measures
```DAX
Bulk Order = CALCULATE([Total Orders], Sales_Data[OrderQuantity] > 1)

Weekend Orders = CALCULATE([Total Orders], Calendar_Lookup[Weekend] = "Weekend")

High Ticket Orders =
CALCULATE(
    [Total Orders],
    FILTER(Product_Lookup, Product_Lookup[ProductPrice] > [Overall Average Price])
)
```

## "% of Whole" Pattern (ALL / DIVIDE)
```DAX
All Orders = CALCULATE([Total Orders], ALL(Sales_Data))
% of all orders = DIVIDE([Total Orders], [All Orders])

All Returns = CALCULATE([Total Returns], ALL(Returns_Data))
% of All Returns = DIVIDE([Total Returns], [All Returns])

Overall Average Price = CALCULATE([Average Retail Price], ALL(Product_Lookup))
```
This is the same `ALL()`-based filter-clearing pattern used to fix the Delivery Success Rate % collision in the Zomato project — used here to compute "share of total" independent of whatever slicer/filter is active.

## Time Intelligence
```DAX
YTD Revenue = CALCULATE([Total Revenue], DATESYTD(Calendar_Lookup[Date]))

Previous Month = CALCULATE([Total Revenue], DATEADD(Calendar_Lookup[Date], -1, MONTH))

Previous Month Orders = CALCULATE([Total Orders], DATEADD(Calendar_Lookup[Date], -1, MONTH))
Previous Month Profit = CALCULATE([Total Profit], DATEADD(Calendar_Lookup[Date], -1, MONTH))
Previous Month Returns = CALCULATE([Total Returns], DATEADD(Calendar_Lookup[Date], -1, MONTH))

10-Day Rolling Revenue =
CALCULATE([Total Revenue], DATESINPERIOD(Calendar_Lookup[Date], MAX(Calendar_Lookup[Date]), -10, DAY))

90-Day Rolling Profit =
CALCULATE([Total Profit], DATESINPERIOD(Calendar_Lookup[Date], MAX(Calendar_Lookup[Date]), -90, DAY))
```

## Targets & Gap Analysis
```DAX
Revenue Target = [Previous Month] * 1.1
Order Target = [Previous Month Orders] * 1.1
Profit Target = [Previous Month Profit] * 1.1

Revenue Target Gap = [Total Orders] - [Order Target]
Order Target Gap = [Total Orders] - [Order Target]
Profit Target Gap = [Total Profit] - [Profit Target]
```
> Note: `Revenue Target Gap` and `Order Target Gap` are currently identical expressions (both compare Total Orders to Order Target). Worth revisiting if the intent was for Revenue Target Gap to compare `[Total Revenue] - [Revenue Target]`.

## What-If Price Simulation (Field Parameter Pattern)
```DAX
Price Adjustment Value = SELECTEDVALUE('Price Adjustment'[Price Adjustment], 0)

Adjusted Price = [Average Retail Price] * (1 + 'Price Adjustment'[Price Adjustment Value])

Adjusted Revenue = SUMX(Sales_Data, Sales_Data[OrderQuantity] * [Adjusted Price])

Adjusted Profit = [Adjusted Revenue] - [Total Cost]
```
Powers a what-if slider (disconnected `Price Adjustment` table) letting users simulate revenue/profit impact of a price change in real time — a common technique for scenario-planning dashboards.
