# Netflix Content Dashboard

A one-page Power BI report that explores a public snapshot of Netflix titles (data to November 2019): what kind of titles exist, where they come from, how they are rated and when they were added.

![Netflix content dashboard](images/dashboard.png)

## What is on the page

| Visual | Shows |
|---|---|
| Column chart | Count of titles by **country** (top countries) |
| Pie chart | Count of titles by **type**: Movie vs TV Show |
| Map | Titles by **country and type** |
| Column chart | Average rating score by **type** |
| Line chart | Average rating score by **year** added |
| Scatter chart | **Duration** against count of rating |
| Table | Individual titles, searchable and sortable |

## What the data shows

- **3.94K movies (67.5%)** and **1.9K TV shows (32.5%)**.
- The **United States** has by far the most titles (about 1.9K), followed by **India** (about 0.7K). A sizeable group has no country listed (shown as "(Blank)").
- Movies and TV shows have a very similar average rating score (about 5.7 vs 5.6).

## Data model

One main table, `netflix_titles_nov_2019`, with a derived numeric **Rating** field built from the rating labels so ratings can be plotted and averaged.

## How to use the report

1. In Power BI Desktop, click a country, type or point on the map to cross-filter the other visuals.
2. Use the table to look up individual titles.

## Known limitations

- Titles with no country appear as "(Blank)" and are not removed.
- The rating score is a numeric mapping of rating labels, so averages are only a rough guide.
- The scatter chart is dominated by a few outliers; filtering by type makes it easier to read.
