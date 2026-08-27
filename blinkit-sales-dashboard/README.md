# Blinkit Grocery Sales Dashboard

A Power BI dashboard analyzing grocery sales performance — item-level sales, outlet performance, and product mix — built on the Blinkit ("India's Last Minute App") grocery dataset, with a dynamic metric-switching feature powered by field parameters.

## Dashboard Pages

| Page | Purpose |
|---|---|
| **Overview** | Sales, item count, rating, and outlet performance at a glance, with a dynamic metric switcher for breakdown charts |

## Data Model

Single fact table with a supporting measures table and a field-parameter table:

- **BlinkIT_Grocery_Data** (fact) — `Item Type`, `Item Fat Content`, `Item Visibility`, `Rating`, `Sales`, `Outlet Size`, `Outlet Location Type`, `Outlet Type`, `Outlet Establishment Year`
- **Measure_Table** — dedicated home for all DAX measures
- **Metrics** — field parameter table (`Metrics`, `Metrics Fields`) letting users dynamically switch which measure the donut chart and clustered bar chart display

## Report Visuals

- KPI cards — Total Sales, Total Items, Avg Sales, Avg Rating
- Donut chart — Item Fat Content, dynamic metric (via field parameter)
- Pie chart — Sales by Outlet Size
- Bar chart — Sales by Item Type
- Clustered bar chart — Outlet Location Type × Item Fat Content, dynamic metric (via field parameter)
- Line chart — Sales trend by Outlet Establishment Year
- Funnel — Sales by Outlet Location Type
- Pivot table — Outlet Type × Total Sales, Total Items, Avg Sales, Avg Rating, Avg Item Visibility
- Slicers — Outlet Size, Outlet Location Type, Item Type, Metrics

## Key DAX Techniques Used

- **Field parameters** — the `Metrics` calculated table uses `NAMEOF()` to let a single slicer swap the measure driving the donut and clustered bar charts at runtime, without duplicating visuals for each metric.
- **Row-context aggregation** — `AVERAGE` and `SUM` applied directly to the fact table for rating and sales measures.
- **Row counting** — `COUNTROWS` used for `Total Items` rather than a `SUM` of a quantity column, since each row represents one item record.

See [`docs/dax-measures.md`](./docs/dax-measures.md) for the full measure list with formulas.

## Tech Stack

- Power BI Desktop
- DAX
- Field parameters

## File

- [`Blinkit.pbix`](./Blinkit.pbix) — open in Power BI Desktop to explore the live model and report

## Screenshots

![Overview](./screenshots/overview.png)
