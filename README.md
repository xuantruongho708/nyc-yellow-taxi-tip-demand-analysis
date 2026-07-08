# NYC Yellow Taxi Recorded Tips & Trip Demand — Portfolio Case Study

## Release status
- **Status:** Released
- **Visibility:** portfolio
- **Version:** v1.0
- **Release date:** 2026-07-04
- **Source project:** `../../03_Projects/nyc_yellow_taxi_tip_demand_analysis`
- **Source resource:** `../../04_Resources/nyc_tlc_yellow_taxi/SOURCE.md`
- **Raw data:** not included

## Portfolio summary
A **SQL / DuckDB-first** descriptive analytics case study on **NYC TLC Yellow Taxi** trip records for
**January–June 2024**. It examines **recorded tip behavior and trip demand** across time (pickup hour),
trip-distance bands, fare bands, and pickup zones. DuckDB scans the monthly Parquet files out-of-core so
the work stays laptop-friendly; results are aggregated and honest. **No ML, no forecasting, no dashboard,
and no causal claim.**

## Key findings
- **Raw rows scanned:** 20,332,093.
- **Valid trip view:** 19,669,934 rows (after period + validity filters).
- **Card-tip view:** 14,985,703 rows (card-paid, recorded tips).
- **Recorded-tip coverage for card-valid trips:** 94.81%.
- **Peak trip demand by pickup hour:** 18:00, with 1,410,101 valid trips (7.169% of trips).
- **Average card-paid recorded tip amount increases across distance bands:** from about **$2.31** in the
  0–1 mi band to about **$15.36** in the 20+ mi band.
- **Average recorded tip as % of fare is highest in the lowest fare band** ($0–10 at about **31.88%**) and
  lower in higher fare bands.
- **Top pickup zones by trip volume** include Midtown Center, Upper East Side South, JFK Airport, Upper
  East Side North, and Midtown East.
- **Airport zones (e.g. JFK, LaGuardia) show higher average recorded card tips** — descriptive only, and
  related to longer trips / fare context rather than any causal effect.

## Charts
![Trip demand by pickup hour](charts/01_trip_demand_by_hour.png)
![Average card-paid recorded tip by pickup hour](charts/02_avg_recorded_tip_by_hour.png)
![Average card-paid recorded tip by distance band](charts/03_recorded_tip_by_distance_band.png)
![Average recorded tip as % of fare by fare band](charts/04_tip_pct_by_fare_band.png)
![Top pickup zones by trip volume](charts/05_top_pickup_zones_by_trip_volume.png)
![Average card-paid recorded tip, top pickup zones](charts/06_avg_recorded_tip_top_pickup_zones.png)

## Method in brief
- **DuckDB scans external monthly Parquet files** directly; the raw data **remains external**.
- A **valid trip view** filters to the analysis period and removes invalid rows (non-positive distance,
  fare, or total; missing pickup/drop-off location).
- A **card-tip view** limits recorded-tip analysis to **`payment_type = 1`** (card-paid recorded tips).
- **Charts are rendered from aggregate CSVs only.**
- **No raw or row-level data** is included in this release.

## Caveats
- **January–June 2024 only.**
- **NYC Yellow Taxi only** (not FHV / green / high-volume for-hire).
- **Recorded tips are card-paid recorded tips only.**
- **Cash tips are missing or under-recorded**, so tip figures reflect card transactions.
- **Descriptive analysis only — no causal claim.**
- **TLC makes no representations as to the accuracy of these data.**
- Terms: **NYC.gov Terms of Use, not Creative Commons.**
- **Raw data not included.**

## What is not included
- Raw Parquet files.
- Row-level data.
- Scripts.
- Local paths.
- Internal working files.
- ML / forecasting / dashboard.

## Attribution
`Source: New York City Taxi & Limousine Commission (TLC), Yellow Taxi Trip Records. Used under NYC.gov Terms of Use. TLC makes no representations as to the accuracy of these data.`

## Reproducibility / source of truth
- Project: `../../03_Projects/nyc_yellow_taxi_tip_demand_analysis`
- Resource provenance: `../../04_Resources/nyc_tlc_yellow_taxi/SOURCE.md`

The **Project remains the source of truth** for reproducibility; this Release is the curated portfolio presentation.
