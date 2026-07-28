# Power BI Projects

A collection of end-to-end Power BI dashboards, each covering data modeling, DAX measure design, and dashboard/UX development. This repo is the Power BI counterpart to my [SQL Projects repo](#) — SQL is used upstream for data extraction/cleaning where applicable, and Power BI is used here for the semantic model and visualization layer.

## Projects

| Project | Domain | Highlights |
|---|---|---|
| [Retail Sales Intelligence Dashboard](./retail-sales-intelligence-dashboard) | Retail / E-commerce Sales | Star-schema model, sales & returns analysis, dynamic field-parameter metrics, what-if price simulation |
| [Zomato Delivery Analytics](./zomato-delivery-analytics) | Food Delivery Operations | Order/delivery/rider performance, time-intelligence measures, operational KPI dashboard |

## Repo Structure

```
power-bi-projects/
├── retail-sales-intelligence-dashboard/
│   ├── Retail_Sales_Intelligence_Dashboard.pbix
│   ├── README.md
│   ├── docs/
│   │   └── dax-measures.md
│   └── screenshots/
├── zomato-delivery-analytics/
│   ├── Zomato.pbix
│   ├── README.md
│   ├── docs/
│   │   └── dax-measures.md
│   └── screenshots/
└── README.md   (you are here)
```

Each project folder is self-contained: open the `.pbix` in Power BI Desktop to explore the live model, or read the project's `README.md` for a summary, data model, and DAX documentation without opening the file.

## Tools & Skills Demonstrated

- Data modeling (star schema design, relationship management, calculated date tables)
- DAX (time intelligence, iterators, filter context control, CALCULATE/ALL patterns)
- Dashboard/report design (multi-page navigation, tooltips, drillthrough, bookmarks)
- Business-focused KPI design for retail and operations domains

## Author

Feel free to connect if you have questions about the modeling or DAX approach used in either project.
