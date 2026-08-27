# DAX Measures — Blinkit Grocery Sales Dashboard

All measures live in `Measure_Table`. Extracted directly from the model.

## Core Measures
```DAX
Total Sales = SUM(BlinkIT_Grocery_Data[Sales])
Total Items = COUNTROWS(BlinkIT_Grocery_Data)
Avg Sales = AVERAGE(BlinkIT_Grocery_Data[Sales])
Avg Rating = AVERAGE(BlinkIT_Grocery_Data[Rating])
```

## Field Parameter — Dynamic Metric Switcher
```DAX
Metrics = {
    ("Avg Rating", NAMEOF('Measure_Table'[Avg Rating]), 0),
    ("Avg Sales", NAMEOF('Measure_Table'[Avg Sales]), 1),
    ("Total Items", NAMEOF('Measure_Table'[Total Items]), 2),
    ("Total Sales", NAMEOF('Measure_Table'[Total Sales]), 3)
}
```
> `Metrics` is a calculated field-parameter table, not a physical measure. Each row pairs a display label with `NAMEOF()` on the target measure and a sort order. A single slicer bound to this table lets the donut chart and clustered bar chart swap between Avg Rating, Avg Sales, Total Items, and Total Sales at runtime — without building four separate visuals.
