# Superstore Sales Analysis | Power BI

## Project Overview
This project presents an interactive Power BI dashboard built to analyze Superstore sales performance. It helps explore sales, profit, orders, product categories, and regional performance.

## Objectives
- Analyze overall sales and profit.
- Track total orders and quantity sold.
- Compare performance across regions and categories.
- Explore sales trends over time.
- Use interactive filters to examine the data.

## Tools & Technologies
- Microsoft Power BI Desktop
- Power Query
- DAX
- CSV Dataset

## Key Performance Indicators (KPIs)
- **Total Sales**
- **Total Profit**
- **Total Orders**
- **Total Quantity**
- **Average Discount**

## DAX Measures

```dax
Total Sales = SUM('Sample - Superstore'[Sales])

Total Profit = SUM('Sample - Superstore'[Profit])

Total Orders = DISTINCTCOUNT('Sample - Superstore'[Order ID])

Total Quantity = SUM('Sample - Superstore'[Quantity])

Average Discount = AVERAGE('Sample - Superstore'[Discount])
```

## Dashboard Features
- KPI Cards
- Regional Sales Analysis
- Monthly Sales Trend
- Category-wise Sales Analysis
- Interactive Slicers for Region, Category, and Segment

## Repository Files

- `Superstore_Sales_Dashboard.pbix` — Power BI dashboard file
- `Sample - Superstore.csv` — Dataset
- `README.md` — Project documentation
- `Screenshots/` — Dashboard screenshots (if added)

## How to Use
1. Download the `.pbix` file from this repository.
2. Open it using Power BI Desktop.
3. If required, reconnect the CSV dataset.
4. Explore the dashboard using its filters and visuals.

## Author
Created as a Data Analytics learning project.
