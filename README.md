# Prediction Markets: Power BI report

A Power BI report on the [Prediction Markets Pipeline](https://github.com/notdrew-ai/prediction-markets-pipeline)'s dbt marts in Databricks. It shows how well Polymarket prices predicted what happened, by horizon, question type and category.

**Status (December 2026):** the semantic model and three report pages are done. The model reproduces the pipeline's published numbers.

It's saved as a Power BI Project (PBIP): the model is in TMDL and the report in PBIR, so every table, relationship, measure and visual is a readable text file in Git.

```mermaid
flowchart LR
    A[Polymarket API] --> B[Daily pipeline<br/>Python on GitHub Actions]
    B --> C[Databricks<br/>dbt marts]
    C --> D[This Power BI report]
```

## The report

Three pages. The first two open at the 24-hour horizon, with a slicer for 7 days; the third is a drill-through that keeps their filters.

**1. Calibration.** Each dot is a 10-point price bucket, sized by its number of forecasts. A dot on the diagonal means the price matched how often the first outcome won. Above the diagonal (blue) outcomes won more often than priced; below it (red), less often. Slicers for horizon, question type and close month.

![Calibration page: ten price buckets along the diagonal, 596,319 forecasts, Brier score 0.149 against a 0.218 baseline](docs/images/calibration.jpg)

**2. Where prices miss.** Categories ranked by calibration error (a category needs 1,000+ forecasts to be ranked), and a matrix of win rate minus price by category and price bucket, red where outcomes won less often than priced.

![Where prices miss page: categories ranked by calibration error, and a red-to-blue matrix of gaps by price bucket](docs/images/where-prices-miss.jpg)

**3. Market detail.** A drill-through page: right-click a category on page 2 and choose Drill through to list its forecasts, each with a link to the market on Polymarket. The screenshot shows cfb (college football) at 24 hours.

![Market detail page for cfb at 24 hours: 12,276 forecasts, one row per forecast with its price, result and Polymarket link](docs/images/market-detail.jpg)

## The model

A star schema, imported from three marts:

| Table | One row per | Source |
|---|---|---|
| Forecasts (fact) | market and horizon (24 hours or 7 days before the close) | `fct_forecasts` |
| Markets | decisively resolved market that has a forecast | `dim_markets` |
| Date | calendar day, joined on the close date | built in Power Query |
| Horizon | horizon (24 hours, 7 days) | built in Power Query |
| Price Bucket | 10-point price bucket (0–10% … 90–100%) | built in Power Query |

Each dimension filters Forecasts one-to-many, in one direction. Auto date/time is off and Date is the marked date table. Category is the first word of the event's URL slug (nba, epl, ucl, …), since the API has no category field.

## Measures

| Measure | Meaning |
|---|---|
| Forecast Count, Market Count | forecasts and distinct markets in the current filters |
| Average Price, Win Rate | the mean forecast, and the share where the first outcome won |
| Calibration Gap (pts) | Win Rate minus Average Price, in percentage points |
| Largest Bucket Gap (pts) | the biggest absolute gap across the ten price buckets |
| Calibration Error (pts) | the forecast-weighted mean of the bucket gaps (expected calibration error) |
| Brier Score | mean of (price − outcome)², lower is better |
| Baseline Brier | p(1 − p), where p is the win rate in the current filters, ignoring the price bucket |
| Skill Score | 1 − Brier / Baseline; above 0 beats always guessing the base rate |
| Brier Score (3 months), Brier Change vs Prior Month | time intelligence on the close date |
| Category Rank | categories ranked by Calibration Error |
| Calibration Error (min 1000 forecasts) | Calibration Error, blank for a category with fewer than 1,000 forecasts; ranks page 2's bar chart |
| Calibration Gap (min 200 forecasts) | Calibration Gap for one category and price bucket, shown when the cell has 200+ forecasts and its category 1,000+ |

The definitions follow the pipeline's [ADR 0007](https://github.com/notdrew-ai/prediction-markets-pipeline/blob/main/docs/decisions/0007-scoring-forecasts.md).

## Checked against the pipeline

The query in `PredictionMarkets.SemanticModel/DAXQueries/Query 1.dax` (DAX query view) returns the pipeline's README numbers:

| Horizon | Forecasts | Brier | Baseline | Skill |
|---|---:|---:|---:|---:|
| 24 hours | 596,319 | 0.149 | 0.218 | 0.316 |
| 7 days | 251,872 | 0.173 | 0.216 | 0.200 |

The largest 24-hour bucket gap is 2.07 points (the pipeline reports "within 2.1"), and the Yes/No and other question splits match too (337,113 and 259,206 forecasts at 24 hours).

## A caveat on the 7-day view

A week before close, prices bunch up near 50%: 45% of 7-day forecasts are priced between 40% and 60%, against 27% at 24 hours. The 40–50% bucket is the one far-off bucket the pipeline found: 55,276 forecasts at an average price of 46.8%, where the first outcome won only 30.7% of the time. The pipeline's [results](https://github.com/notdrew-ai/prediction-markets-pipeline#results) trace it mostly to soccer "will this team win?" markets whose prices had moved before the forecast, and leave the cause as an open question.

The drill-through shows how flat some week-out prices are. In lec, the six Austin FC vs. Club Puebla goal lines were all quoted between 46% and 56.5% a week before the game, including over 0.5 goals at 51.5% and over 5.5 goals at 51.0%. A considered forecast wouldn't price those two the same. That's why the report opens at 24 hours, where every bucket is within 2.1 points.

## Open it

1. Install Power BI Desktop (free, from the Microsoft Store).
2. Clone this repo and open `PredictionMarkets.pbip`.
3. In Transform data → Edit parameters, set `DatabricksHost` and `DatabricksHttpPath` to your SQL warehouse's Server hostname and HTTP path. The warehouse needs the pipeline's marts.
4. Sign in with a Databricks personal access token (scope type: BI Tools) when Power BI asks.
5. Refresh.

## Keeping the workspace out of Git

The two connection parameters hold placeholders in Git. CI fails a pull request if a Databricks workspace address or warehouse path appears in any file, if Power BI's data cache or local settings are committed, if a TMDL file is indented with spaces, or if a project file isn't valid JSON.

## How I built this

The semantic model (TMDL and DAX) and the three report pages (PBIR) were written with Claude, Anthropic's AI assistant, and checked in Power BI Desktop against the pipeline's published numbers.

## Data

Public Polymarket market data, collected by the pipeline. See its [data source and terms note](https://github.com/notdrew-ai/prediction-markets-pipeline/blob/main/docs/decisions/0001-data-source.md).

## License

[MIT](LICENSE)
