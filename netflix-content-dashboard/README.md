# Netflix Content Dashboard

A one-page Power BI report that explores a public snapshot of Netflix titles (data to November 2019): what kind of titles exist, where they come from, how they are rated and when they were added.

## What is on the page

| Visual | Shows |
|---|---|
| Column chart | Titles by **country** |
| Pie chart | Share of **Movies vs TV Shows** (count of titles) |
| Column chart | Titles by **type** |
| Scatter chart | **Duration** by **rating** category |
| Line chart | Trend by **year added** to Netflix |
| Map | Where titles come from, split by type |
| Table | Title, rating, duration and type, for looking up individual titles |

## Data model

One main table, `netflix_titles_nov_2019`, with a derived numeric **Rating** field built from the rating labels so ratings can be plotted.

## How to use the report

1. In Power BI Desktop, click a country, type or rating to cross-filter the other visuals.
2. Use the table to look up individual titles.
