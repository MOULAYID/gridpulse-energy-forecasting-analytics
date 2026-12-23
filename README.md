# GridPulse: French Electricity Demand Analytics

GridPulse is a Python and PostgreSQL prototype for analyzing French electricity demand. It ingests half-hourly RTE observations, checks data quality, and publishes reporting views for Power BI.

## Implemented

- Python ingestion and validation for timestamps, units, duplicate readings, and gaps.
- Idempotent PostgreSQL loading and hourly, daily, and completeness views.
- A Docker Compose configuration for local PostgreSQL, a unit test suite, and the [GridPulse Power BI Desktop report](powerbi/GridPulse.pbix).

The current reporting views group observations by UTC. Estimated energy totals are available only for complete intervals. See the [SQL analytics notes](docs/phase-3-sql-analytics.md) for definitions and caveats.

## Run locally

Use Python 3.11 or later. Set up a virtual environment and install the project with `python -m pip install -e ".[dev]"`. Run `python -m pytest` for the offline tests.

The [ingestion guide](docs/phase-1-ingestion.md), [PostgreSQL guide](docs/phase-2-postgres.md), and [SQL analytics guide](docs/phase-3-sql-analytics.md) cover the pipeline in order. The [data contracts](docs/data-contracts.md) document source formats and validation.

## Planned work

Longer observation windows, weather features, chronological forecast comparisons, and a published report remain on the [roadmap](docs/roadmap.md).
