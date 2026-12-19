# Car Sales Dashboard

A one-page Power BI report that summarises car sales for a sales manager: how much was sold, by whom, of what, and when.

## What is on the page

| Visual | Shows |
|---|---|
| KPI cards | **Total Sales**, **Cars Sold**, **Total Commission**, **Average Sale Price** |
| Column chart | Sales by **car make** |
| Line chart | Sales over time, by **year and month** (drill-down date hierarchy) |
| Bar chart | Sales by **salesperson** |
| Pie chart | Sales share by **car year** (model year) |
| Slicers | Filter everything by **car make**, **salesperson** and **date** |
| Q&A visual | Ask a question in plain English, for example "total sales by car make" |

## Data model

One table, `car_sales_data`, with these fields used in the report: Car Make, Car Year, Salesperson, Date, Sale Price, and the measures Total Sales, Cars Sold, Total Commission and Average Sale Price.

## How to use the report

1. In Power BI Desktop, pick a make, salesperson or date range in the slicers; the KPI cards and charts update together.
2. Click a bar, slice or column to cross-filter the other visuals.
