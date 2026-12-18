# Twin Cities Affordable Housing Production, 2019-2024

An R analysis of housing production in the seven-county Twin Cities metro area: how many units were produced each year, what type they were, who they were affordable to, and where they were built.

## Data

Metropolitan Council housing production data (`DataDownload-HSGPRODCALCUNIONVW.csv`, 93,600 rows). Each row is one combination of community, year, housing type, tenure and cost level, with the number of units (`QUANTITY`).

The data file is not included in this repository. Download it from the Metropolitan Council's open data site and place it in the same folder as the `.Rmd` file. (Add the download link here.)

## Files

- `Affordable_housing.Rmd`: the analysis (R Markdown)
- `Affordable_housing.html`: the knitted report with tables and charts

## How to run

1. Install R and the `tidyverse` and `scales` packages.
2. Put the CSV in the same folder as `Affordable_housing.Rmd`.
3. Open the file in RStudio and click Knit.

## What the analysis covers

1. Data quality checks (missing values, negative counts, duplicates, row counts by year)
2. Production by year, with year-over-year change
3. Affordability: units by cost level, grouped as affordable (80% AMI or less), moderate (81-115% AMI) and market rate
4. Housing type and tenure
5. Geography: community designation, county and the top 10 communities

## Key findings

- 116,694 units were produced over 2019-2024. Production peaked in 2021 (23,193 units) and fell to 13,061 in 2024, a drop of 43.7%.
- Market-rate units were 55% to 68% of units each year. Units affordable at 80% AMI or less were 25.9% of the total, ranging from 20.2% (2024) to 32.5% (2022).
- Multifamily (5+ units) was the largest housing type from 2019 to 2023. The fall in multifamily units accounts for about 84% of the drop in total production.
- Hennepin County had the most units (49,627). Minneapolis and St. Paul together produced 27,306 units.

## Limitations

- The analysis is descriptive. It does not adjust for population, income, land or demand.
- "Affordable" is a grouping of the dataset's cost levels (see section 3 of the report). Other definitions would change the shares.
- How units are counted (for example permitted vs. completed) should be confirmed in the Metropolitan Council's documentation.
- The tenure code `COP` is used as written in the data and is not interpreted.

## Tools

R, tidyverse, ggplot2, R Markdown
