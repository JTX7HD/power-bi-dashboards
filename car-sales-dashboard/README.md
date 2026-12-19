# Car Sales Dashboard

A one-page Power BI report that summarises car sales for a sales manager: how much was sold, by whom, of what, and when.

![Car sales dashboard](images/dashboard.png)

## Headline numbers

| Total sales | Cars sold | Average sale price | Total commission |
|---:|---:|---:|---:|
| 217.56M | 7,257 | 29.98K | 21.76M |

## What is on the page

| Visual | Shows |
|---|---|
| KPI cards | **Total Sales**, **Cars Sold**, **Average Sale Price**, **Total Commission** |
| Column chart | Sum of sale price by **car make** (Ford, Honda, Nissan, Chevrolet, Toyota) |
| Line chart | Sum of sale price by **year and month** (date hierarchy) |
| Bar chart | Sum of sale price by **salesperson** (scrollable) |
| Pie chart | Average sale price by **car (model) year** |
| Slicers | Filter everything by **date**, **car make** and **salesperson** |
| Q&A visual | Ask a question in plain English, for example "top car models by total commission" |

## What the data shows

- Sales are spread close to evenly across the five makes, with Ford slightly ahead.
- Average sale price barely changes with model year: every year sits between about 29.3K and 31.3K.
- Salespeople differ a lot more than makes do, with David Smith first on the bar chart.
- Commission is 10% of total sales (21.76M of 217.56M).

## Data model

One table, `car_sales_data`. Fields used: Car Make, Car Year, Salesperson, Date, Sale Price, plus the measures **Total Sales**, **Cars Sold**, **Total Commission** and **Average Sale Price**.

## How to use the report

1. In Power BI Desktop, pick a make, salesperson or date range in the slicers; the KPI cards and charts update together.
2. Click a bar, slice or column to cross-filter the other visuals.

## Known limitations

- The line chart drops sharply at the end because the last month in the data is incomplete; it is not a real collapse in sales.
- Date and salesperson slicers are long lists; a date-range or dropdown slicer would be easier to use.
