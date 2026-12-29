# Chocolate Sales Dashboard (Excel)

An interactive sales dashboard built in Excel with Power Query and a Power Pivot data model: four dashboard pages driven by pivot tables and pivot charts, with slicers for year and product category.

![Overview page](screenshots/1-overview.png)

The finished workbook has five sheets, 19 pivot tables and 26 charts, with year and category slicers shared across the dashboard pages.

This is the final project of a data-analysis course. The workbook started from the course's starter file and the course-provided sample data set; the data model, the pivot tables, the charts and the dashboard pages are what I built on top of it. The screenshots carry the course's branding for that reason.

## Data model

The model is a star schema inside Power Pivot. `shipments` is the fact table and holds one row per shipment (`ShipmentID`, `SPID`, `PID`, `GID`, `Shipdate`, `Amount`). It has many-to-one relationships with four dimension tables:

| Table | Fields | Links to `shipments` |
| --- | --- | --- |
| `people` | `Sales_person`, `Team`, `Picture`, `SPID` | `SPID` |
| `products` | `Product`, `Category`, `Cost_per_box`, `PID` | `PID` |
| `locations` | `Geo`, `Region`, `GID` | `GID` |
| `calendar` | `cal_date`, `Month_num`, `month_name`, `year`, `weekday_num` | `Shipdate` |

Keeping the four dimensions separate from the fact table removes duplicated descriptive data and lets the same measures be cut by product, salesperson, team, country, region and time without rebuilding anything.

![Data model relationships](screenshots/5-data-model-relationships.png)

## Data preparation

Power Query loads the source workbook and adds the calculated columns the model and the pivots need, including the calendar fields used for the time analysis. The pivot tables then aggregate the fact table through the data model.

## Measures and KPIs

The KPI cards on each page are built on the fact table through the data model:

- **Sales and volume:** Total Sales, Total Boxes, Total Net Boxes, Avg Cost per Box, Total Cost
- **Orders:** Total Orders, Non Cancelled Orders, Cancelled Orders, Cancellation Rate
- **Catalogue:** # Products, # Category
- **People:** # Sales person, # Team

Cancelled orders can be excluded from the analysis, which is the main reason the order counts and the cancellation rate are broken out separately from the sales figures.

## Dashboard pages

### Overview

The headline numbers (total sales, total boxes, non-cancelled orders, total cost), a monthly sales trend across 2023 and 2024, sales by product category, and the regional split of sales.

### Products

![Products page](screenshots/2-products.png)

Product-level KPIs (# products, # categories, total net boxes, average cost per box), average cost per box by category, the share of sales by category, and the top 10 products by sales.

### Orders

![Orders page](screenshots/3-orders.png)

Order counts and cancellation rate, monthly sales against the number of shipments, sales by region, shipments by location, and the monthly sales curve.

### Salesperson Performance

![Salesperson page](screenshots/4-salesperson.png)

Total sales, number of salespeople and number of teams, the top 5 salespeople by boxes sold, net sales by team, and the top 5 salespeople by sales.

A fifth sheet, **Calculations**, holds the pivot tables that feed the charts.

## Headline figures

| Figure | Value |
| --- | --- |
| Total sales | 42,613,081 |
| Total boxes | 3,607,448 |
| Non-cancelled orders | 7,534 |
| Total cost | 23,285,428 |
| Products | 22 in 3 categories |
| Salespeople | 25 in 4 teams |

All figures are for 2023 and 2024 together, with cancelled orders excluded from the sales and order counts shown above.

## Repository contents

```
Chocolate_Sales_Dashboard.xlsx         the finished workbook
Final_Project_Requirements.pdf         the course brief for the project
Reflection.txt                         my written reflection on the project
README.md                              this file
screenshots/                           one screenshot per dashboard page, plus the data model
data/sample-chocolate-sales-data-all.xlsx   the course-provided source data
```

- [Reflection.txt](Reflection.txt)
- [Source data](data/sample-chocolate-sales-data-all.xlsx)
- [Project brief](Final_Project_Requirements.pdf)

## Notes

- The workbook is uploaded exactly as it was finished, without re-saving or editing.
- It needs Excel with Power Pivot (the data model is part of the file) to open with the dashboards intact.
