# GridPulse: French Electricity Demand Analytics

**Status: planning.** This repository outlines a proposed electricity demand analytics and forecasting project for France. It currently contains project documentation only.

## Project questions

- How does demand vary by hour, weekday, season, and weather?
- How well do simple historical baselines perform compared with weather-aware forecasts?
- Which forecast errors matter most for peak-demand analysis?

## Proposed workflow

1. Document public electricity demand and weather sources, including time zones, units, and geographic coverage.
2. Build reproducible ingestion and validation for timestamps, gaps, and duplicate observations.
3. Compare forecasting methods using chronological holdouts and report performance against a simple baseline.
4. Present demand patterns, forecasts, and limitations in a Power BI dashboard.

The planned stack includes Python, PostgreSQL, and Power BI. There is no runnable pipeline, trained model, or dashboard to install yet.
