# Prediction Markets: Power BI report

A Power BI report on the [Prediction Markets Pipeline](https://github.com/notdrew-ai/prediction-markets-pipeline)'s dbt marts in Databricks. It shows how well Polymarket prices predicted what happened, by horizon, question type and category.

**Status (December 2026):** the semantic model is done and reproduces the pipeline's published numbers. The report pages are next.

It's saved as a Power BI Project (PBIP): the model is in TMDL and the report in PBIR, so every table, relationship, measure and visual is a readable text file in Git.

```mermaid
flowchart LR
    A[Polymarket API] --> B[Daily pipeline<br/>Python on GitHub Actions]
    B --> C[Databricks<br/>dbt marts]
    C --> D[This Power BI report]
```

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

The definitions follow the pipeline's [ADR 0007](https://github.com/notdrew-ai/prediction-markets-pipeline/blob/main/docs/decisions/0007-scoring-forecasts.md).

## Checked against the pipeline

The query in `PredictionMarkets.SemanticModel/DAXQueries/Query 1.dax` (DAX query view) returns the pipeline's README numbers:

| Horizon | Forecasts | Brier | Baseline | Skill |
|---|---:|---:|---:|---:|
| 24 hours | 596,319 | 0.149 | 0.218 | 0.316 |
| 7 days | 251,872 | 0.173 | 0.216 | 0.200 |

The largest 24-hour bucket gap is 2.07 points (the pipeline reports "within 2.1"), and the Yes/No and other question splits match too (337,113 and 259,206 forecasts at 24 hours).

## Open it

1. Install Power BI Desktop (free, from the Microsoft Store).
2. Clone this repo and open `PredictionMarkets.pbip`.
3. In Transform data → Edit parameters, set `DatabricksHost` and `DatabricksHttpPath` to your SQL warehouse's Server hostname and HTTP path. The warehouse needs the pipeline's marts.
4. Sign in with a Databricks personal access token (scope type: BI Tools) when Power BI asks.
5. Refresh.

## Keeping the workspace out of Git

The two connection parameters hold placeholders in Git. CI fails a pull request if a Databricks workspace address or warehouse path appears in any file, if Power BI's data cache or local settings are committed, if a TMDL file is indented with spaces, or if a project file isn't valid JSON.

## How I built this

The semantic model (TMDL and DAX) was written with Claude, Anthropic's AI assistant, and checked against the pipeline's published numbers before the first commit. I'm building the report pages in Power BI Desktop.

## Data

Public Polymarket market data, collected by the pipeline. See its [data source and terms note](https://github.com/notdrew-ai/prediction-markets-pipeline/blob/main/docs/decisions/0001-data-source.md).

## License

[MIT](LICENSE)
