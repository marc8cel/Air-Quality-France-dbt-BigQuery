# Air Quality France — dbt + BigQuery

## Objective

This project is a mini data engineering pipeline based on public air quality data for France.

The goal is to build a simple, clean, and well-documented pipeline, from raw data ingestion to the creation of analytics-ready tables.

## Why this project?

Many data engineering roles require experience with dbt and modern ELT practices.
While dbt was not part of the production stack in my previous company, I have worked on closely related problems: data ingestion, SQL transformations, orchestration, monitoring, anomaly detection, and building reliable internal tools used by business teams.

This project aims to make that bridge explicit.

Through this project, I aim to show that I can transfer my production experience with data ingestion, SQL transformations, orchestration, and data quality to a modern dbt-based ELT workflow.

## Data source

This project uses public data from Atmo France, available on data.gouv.fr.

**Main dataset:** Daily Air Quality Index by municipality - ATMO index

- Dataset page: https://www.data.gouv.fr/datasets/indice-de-la-qualite-de-lair-quotidien-par-commune-indice-atmo/
- Direct CSV source: https://data.atmo-france.org/geoserver/ind/ows?service=WFS&request=GetFeature&TypeNames=ind_atmo_2021&outputformat=csv

The CSV file contains daily air quality indices by municipality, including forecasts for the current and following day, as well as recent historical data.

## Tech stack

- Python
- BigQuery
- dbt
- SQL
- GitHub

## Target architecture

```
Atmo France / data.gouv CSV
        ↓
Python ingestion
        ↓
BigQuery raw tables
        ↓
dbt staging models
        ↓
dbt intermediate models
        ↓
dbt marts
        ↓
dbt tests + documentation
```

## Business questions

This project aims to answer several analytical questions:

- Which municipalities most often have poor air quality?
- Which pollutants are most often associated with bad index values?
- How does air quality evolve over time?
- Which areas show the most variation?
- Is there missing, inconsistent, or abnormal data?

## Project structure

```
.
├── data/
│   └── .gitkeep
├── scripts/
│   └── .gitkeep
├── dbt/
│   └── .gitkeep
├── docs/
│   └── .gitkeep
├── README.md
└── .gitignore
```

## Planned dbt models

### Raw
Data loaded as-is from the source.
- `raw_air_quality_observations`

### Staging
Cleaning, column renaming, and type casting.
- `stg_air_quality_observations`

### Intermediate
Intermediate tables to prepare aggregations.
- `int_daily_city_air_quality`

### Marts
Final tables intended for analysis.
- `mart_city_air_quality_summary`
- `mart_pollutant_monthly_trends`

## Planned data quality tests

- non-null dates
- non-null municipality codes
- valid index values
- no duplicates on primary keys
- consistency between municipality, date, and air quality index

