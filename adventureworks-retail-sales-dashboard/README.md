# Retail Sales Intelligence Dashboard

A multi-page Power BI dashboard analyzing sales, returns, and customer behavior for a global retail business (built on the AdventureWorks retail dataset), with a dynamic what-if price simulation feature.

## Dashboard Pages

| Page | Purpose |
|---|---|
| **Executive Dashboard** | High-level KPIs — revenue, profit, orders, returns, targets vs. actuals |
| **Map** | Geographic sales distribution across Territory/Country/Region |
| **Customer Detail** | Customer-level segmentation and behavior (income, priority, education) |
| **Product Detail** | Product-category performance, pricing, and return-rate breakdown |
| **Category Tooltip** | Report-page tooltip surfaced on hover for category-level context |

## Data Model

Star schema with one fact table for sales and a separate fact table for returns, both connecting to shared dimensions:

- **Sales_Data** (fact) — order-level transactions: `OrderDate`, `OrderNumber`, `OrderQuantity`, `RetailPrice`, `CustomerKey`, `ProductKey`
- **Returns_Data** (fact) — return transactions: `ReturnDate`, `ReturnQuantity`, `ProductKey`, `TerritoryKey`
- **Customer_Lookup** — demographics: income, birth year, education, customer priority
- **Product_Lookup → Product_Subcategories_Lookup → Product_Categories_Lookup** — 3-tier product hierarchy
- **Territory_Lookup** — Continent → Country → Region geographic hierarchy
- **Calendar_Lookup** — date dimension (marked as Date Table) driving all time intelligence
- **Price Adjustment** — disconnected table powering a what-if price simulation slider
- **Measure_Table** — dedicated home for all DAX measures (best practice: keeps measures out of physical tables)

## Key DAX Techniques Used

- **Time intelligence**: `DATESYTD`, `DATEADD`, `DATESINPERIOD` for YTD, prior-month, and rolling windows
- **Filter context control**: `CALCULATE` + `ALL()` to compute "% of total" independent of active slicers
- **Iterators**: `SUMX` for revenue/cost that require row-by-row multiplication
- **What-if parameter pattern**: `SELECTEDVALUE` on a disconnected table to drive a live price-adjustment simulation
- **Target/gap analysis**: prior-period measures scaled by a growth factor to model simple targets

See [`docs/dax-measures.md`](./docs/dax-measures.md) for the full measure list with formulas and notes.

## Tech Stack

- Power BI Desktop
- DAX
- Source dataset: AdventureWorks (retail sales & returns)

## File

- [`Retail_Sales_Intelligence_Dashboard.pbix`](./Retail_Sales_Intelligence_Dashboard.pbix) — open in Power BI Desktop to explore the live model and report

## Screenshots

```md
![Executive Dashboard](./screenshots/executive-dashboard.png)
![Map](./screenshots/map.png)
![Customer Detail](./screenshots/customer-detail.png)
![Product Detail](./screenshots/product-detail.png)
![Category Tooltip](./screenshots/category-tooltip.png)
```
