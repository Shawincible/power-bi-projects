# DAX Measures — Zomato Delivery Analytics

All measures live in `measure_table`. Extracted directly from the model.

## Core Volume Measures
```DAX
Total Orders = DISTINCTCOUNT(orders_data[order_id])
Total Revenue = SUM(orders_data[total_amount])
Average Order Value = DIVIDE([Total Revenue], [Total Orders])
Total Customers = DISTINCTCOUNT(customers_lookup[customer_id])
Total Restaurants = DISTINCTCOUNT(restaurants_lookup[restaurant_id])
Total Riders = DISTINCTCOUNT(riders_lookup[rider_id])
Total Deliveries = DISTINCTCOUNT(deliveries_lookup[delivery_id])
Total Order Item = COUNTROWS(orders_data)
```

## Order Status Measures
```DAX
Completed Orders = CALCULATE([Total Orders], orders_data[order_status] = "Completed")
Cancelled Orders = CALCULATE([Total Orders], orders_data[order_status] = "Cancelled")
Pending Orders = CALCULATE([Total Orders], orders_data[order_status] = "Preparing")

Order Completion Rate % = DIVIDE([Completed Orders], [Total Orders])
Order Cancellation Rate = DIVIDE([Cancelled Orders], [Total Orders])
```

## Delivery Performance
```DAX
Successful Deliveries = CALCULATE([Total Deliveries], deliveries_lookup[delivery_status] = "Delivered")
Pending Deliveries = CALCULATE([Total Deliveries], deliveries_lookup[delivery_status] = "Delayed")

Delivery Success Rate % =
VAR TotalDel =
    CALCULATE([Total Deliveries], ALL(deliveries_lookup[delivery_status]))
VAR SuccessDel =
    CALCULATE(
        [Total Deliveries],
        ALL(deliveries_lookup[delivery_status]),
        deliveries_lookup[delivery_status] = "Delivered"
    )
RETURN
    DIVIDE(SuccessDel, TotalDel)

Average Delivery Time = AVERAGE(deliveries_lookup[Delivery Duration])
Max Delivery Time = MAX(deliveries_lookup[Delivery Duration])
```
> `Delivery Success Rate %` explicitly clears the `delivery_status` filter with `ALL()` before reapplying its own "Delivered" filter — this avoids the CALCULATE filter-collision bug where slicing by Cancelled/Delayed would otherwise return a meaningless rate (see project history / commit notes for the before/after).

## Rider, Customer & Restaurant Ratios
```DAX
Deliveries per rider = DIVIDE([Total Deliveries], [Total Riders])
Orders per Customer = DIVIDE([Total Orders], [Total Customers])
Revenue per restaurants = DIVIDE([Total Revenue], [Total Restaurants])
Orders per Restaurant = DIVIDE([Total Orders], [Total Restaurants])

Top Restaurant by Revenue =
CALCULATE(
    MAX(restaurants_lookup[restaurant_name]),
    TOPN(1, VALUES(restaurants_lookup[restaurant_id]), [Total Revenue], DESC)
)
```

## Time Intelligence
*(requires `date_table` marked as a Date Table, related to `orders_data[order_date]`)*
```DAX
MTD Revenue = TOTALMTD([Total Revenue], date_table[Date])
YTD REVENUE = TOTALYTD([Total Revenue], date_table[Date])

Last Month Revenue = CALCULATE([Total Revenue], DATEADD(date_table[Date], -1, MONTH))
Last Month Orders = CALCULATE([Total Orders], DATEADD(date_table[Date], -1, MONTH))

Revenue MoM Growth % = DIVIDE([Total Revenue] - [Last Month Revenue], [Last Month Revenue])
Orders MoM Growth % = DIVIDE([Total Orders] - [Last Month Orders], [Last Month Orders])
```
> `MTD Revenue` / `Last Month Revenue` are only meaningful at the Month/Day grain — wrap them in `IF(ISINSCOPE(date_table[Month]) || ISINSCOPE(date_table[Day]), ...)` if they're displayed in a matrix that also shows Year/Quarter rows, otherwise the Year/Quarter rows will show a single month's worth of data rather than the full period.
