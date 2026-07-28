# Zomato Delivery Analytics

A Power BI dashboard analyzing food delivery operations — order volume, revenue, delivery performance, and rider efficiency — built on a Zomato-style delivery dataset. Companion project to a SQL analysis of the same dataset.

## Dashboard Pages

| Page | Purpose |
|---|---|
| **Executive Overview** | Revenue, orders, order status mix, and city-level performance at a glance |
| **Restaurant Performance** | Revenue and order volume by restaurant, top performers, city breakdown |
| **Delivery & Rider Performance** | Delivery success rate, average delivery time, rider leaderboard |

## Data Model

Star schema with `orders_data` as the central fact table:

- **orders_data** (fact) — `order_id`, `order_date`, `order_time`, `order_item`, `order_status`, `total_amount`, `customer_id`, `restaurant_id`
- **deliveries_lookup** — `delivery_id`, `delivery_status`, `Delivery Duration`, linked to `order_id` and `rider_id`
- **customers_lookup** — `customer_id`, `customer_name`, `reg_date`
- **restaurants_lookup** — `restaurant_id`, `restaurant_name`, `city`, `opening_hours`
- **riders_lookup** — `rider_id`, `rider_name`, `sign_up`
- **date_table** — calculated Date Table driving all time intelligence, related to `orders_data[order_date]`
- **measure_table** — dedicated home for all DAX measures

## Key DAX Techniques Used

- **Filter-collision avoidance**: `Delivery Success Rate %` uses `CALCULATE` + `ALL()` on the same column it filters, so the KPI stays correct regardless of which delivery-status slicer option is selected — a fix for a common CALCULATE pitfall (filtering a column that's simultaneously sliced elsewhere).
- **Time intelligence**: `TOTALMTD`, `TOTALYTD`, `DATEADD` for MTD/YTD revenue and month-over-month growth.
- **Ratio/KPI measures**: `DIVIDE` throughout to safely handle zero-division across all rate/average measures.
- **Ranking**: `TOPN` to identify the top restaurant by revenue dynamically.

See [`docs/dax-measures.md`](./docs/dax-measures.md) for the full measure list with formulas and notes.

## Tech Stack

- Power BI Desktop
- DAX
- Companion SQL project (data exploration/cleaning) — see SQL Projects repo

## File

- [`Zomato.pbix`](./Zomato.pbix) — open in Power BI Desktop to explore the live model and report

## Screenshots

```md
![Executive Overview](./screenshots/executive-overview.png)
![Restaurant Performance](./screenshots/restaurant-performance.png)
![Delivery & Rider Performance](./screenshots/delivery-&-rider-performance.png)
```
