# 🚕 NYC Taxi & Weather Data Warehouse

### An end-to-end analytics engineering project: multi-source ingestion → data cleaning → dimensional modeling (Star Schema) → advanced SQL analytics → automated validation.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.x-150458?logo=pandas&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.x-D71F00?logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Data%20Warehouse-003B57?logo=sqlite&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Table of Contents
1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Data Sources](#3-data-sources)
4. [Data Cleaning & Quality Rules](#4-data-cleaning--quality-rules)
5. [Dimensional Model (Star Schema)](#5-dimensional-model-star-schema)
6. [Analytical Queries](#6-analytical-queries)
7. [Key Findings](#7-key-findings)
8. [Validation & Data Integrity](#8-validation--data-integrity)
9. [Design Decisions](#9-design-decisions)
10. [Limitations & Future Work](#10-limitations--future-work)
11. [How to Run](#11-how-to-run)
12. [Repository Structure](#12-repository-structure)

---

## 1. Overview

This project answers a simple business question — **"how do time, place, payment method and weather shape taxi demand in New York City?"** — by building a small but complete data warehouse.

Three independent sources in three different formats (CSV, JSON, relational DB) are ingested, cleaned, conformed and loaded into a **Kimball-style Star Schema** with **two fact tables that share a conformed date dimension**. That design makes it possible to join *trip events* with *daily weather* — something none of the sources can do on its own.

**Highlights**

- 3 heterogeneous sources: **CSV + JSON + SQLite**
- **2 fact tables** at different grains (trip-level and day-level) sharing a **conformed dimension**
- A **role-playing dimension** (`dim_zone` used as both pickup and dropoff)
- **Surrogate keys** across all dimensions
- **Enforced referential integrity** (`PRAGMA foreign_keys = ON`)
- **10 analytical SQL queries** covering joins, `HAVING`, `CASE`, subqueries, CTEs and window functions
- **Automated validation** with `assert`-based checks on keys and grain
- Fully **reproducible** (fixed random seed, offline-capable, idempotent load)

---

## 2. Architecture

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        A["taxi_trips.csv<br/>NYC TLC Yellow Taxi"]
        B["taxi_zones.json<br/>NYC Open Data API"]
        C["weather_source.db<br/>NOAA Central Park"]
    end

    subgraph ETL["Extract / Transform (pandas)"]
        D["Clean & validate<br/>trips"]
        E["Clean & dedupe<br/>zones"]
        F["Impute & classify<br/>weather"]
    end

    subgraph DWH["nyc_taxi_dwh.db (SQLAlchemy + SQLite)"]
        G[("4 Dimensions")]
        H[("2 Fact tables")]
    end

    I["10 SQL analytics<br/>+ Validation"]

    A --> D --> H
    B --> E --> G
    C --> F --> H
    F --> G
    G --- H
    H --> I
```

---

## 3. Data Sources

| # | Source | Format | File | Content |
| :-: | :--- | :--- | :--- | :--- |
| 1 | [NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | **CSV** | `taxi_trips.csv` | 15,000 trips — 5,000 randomly sampled per month (Jan–Mar 2024, `random_state=42`) |
| 2 | [NYC Open Data — Taxi Zones](https://data.cityofnewyork.us/resource/8meu-9t5y.json) | **JSON** | `taxi_zones.json` | Zone id → borough and zone name lookup |
| 3 | [NOAA NCEI — Central Park (`USW00094728`)](https://www.ncei.noaa.gov/) | **SQLite** | `weather_source.db` | Daily TMAX, TMIN, TAVG, PRCP, SNOW, AWND (91 days) |

> All three source files are committed to the repo, so the project **runs fully offline**. The notebook only downloads data when a file is missing or `FORCE_DOWNLOAD = True`.

---

## 4. Data Cleaning & Quality Rules

| Source | Rule | Why |
| :--- | :--- | :--- |
| **Zones** | Drop null/duplicate `location_id`; cast to `int`; add TLC codes **264** (Unknown) and **265** (Outside NYC) | Trips reference these two codes, but the API does not return them — without them valid trips would be orphaned |
| **Weather** | `TAVG` missing → `(TMAX + TMIN) / 2` | Preserves a realistic average instead of dropping the day |
| | `PRCP`, `SNOW` missing → `0` | No report means no precipitation recorded |
| | `AWND` missing → median | Robust to outliers |
| | Classify each day: `Snowy` > `Rainy` > `Cold` (avg ≤ 2 °C) > `Clear` | Creates a business-friendly weather category |
| **Trips** | Drop exact duplicates; parse timestamps; keep Q1 2024 only | Removes noise and out-of-range records |
| | `passenger_count` null or ≤ 0 → `1` | Meter-reported zeros are data-entry artifacts |
| | Trip duration between **1 and 180 min** | Removes zero-length and runaway trips |
| | Distance in **(0, 100]** miles; fare in **(0, 500]**; tip ≥ 0; total > 0 | Removes impossible values |
| | Pickup and dropoff must exist in `dim_zone` | Guarantees referential integrity |

**Result:** 15,000 → **14,435 trips** (565 removed, 3.8 %). Flags per rule overlap, e.g. a single row can fail both distance and fare checks.

---

## 5. Dimensional Model (Star Schema)

```mermaid
erDiagram
    dim_date {
        int date_key PK "YYYYMMDD"
        text full_date
        int year
        int month
        text month_name
        text day_name
        int is_weekend
    }
    dim_zone {
        int zone_key PK
        int location_id UK
        text borough
        text zone_name
    }
    dim_payment {
        int payment_key PK
        int payment_type_id UK
        text payment_name
    }
    dim_weather_condition {
        int condition_key PK
        text condition_name UK
    }
    fact_trips {
        int trip_id PK
        int date_key FK
        int pickup_zone_key FK
        int dropoff_zone_key FK
        int payment_key FK
        int passenger_count
        real trip_distance
        real trip_duration_min
        real fare_amount
        real tip_amount
        real total_amount
    }
    fact_daily_weather {
        int weather_id PK
        int date_key FK "UNIQUE"
        int condition_key FK
        real temp_max_c
        real temp_min_c
        real temp_avg_c
        real precipitation_mm
        real wind_speed_mps
    }

    dim_date ||--o{ fact_trips : "date_key"
    dim_date ||--|| fact_daily_weather : "date_key"
    dim_zone ||--o{ fact_trips : "pickup_zone_key"
    dim_zone ||--o{ fact_trips : "dropoff_zone_key"
    dim_payment ||--o{ fact_trips : "payment_key"
    dim_weather_condition ||--o{ fact_daily_weather : "condition_key"
```

### Grain declaration

| Table | Type | Grain |
| :--- | :--- | :--- |
| `fact_trips` | Fact | **1 row = 1 taxi trip** |
| `fact_daily_weather` | Fact | **1 row = 1 day of NYC weather** |
| `dim_date` | **Conformed** dimension | 1 row = 1 calendar date — shared by both facts |
| `dim_zone` | **Role-playing** dimension | 1 row = 1 taxi zone — used as *pickup* and *dropoff* |
| `dim_payment` | Dimension | 1 row = 1 payment type |
| `dim_weather_condition` | Dimension | 1 row = 1 weather category (`Clear`, `Cold`, `Rainy`, `Snowy`) |

---

## 6. Analytical Queries

| # | Business question | SQL techniques |
| :-: | :--- | :--- |
| Q1 | How do trips and revenue evolve month by month? | `GROUP BY`, `COUNT`, `SUM`, `AVG` |
| Q2 | Does weather affect taxi demand? | Join across **both facts** via the conformed `dim_date` |
| Q3 | What are the 10 busiest routes? | Self-join of `dim_zone` (role-playing) |
| Q4 | Which pickup zones generate the most revenue? | `GROUP BY` + `HAVING` |
| Q5 | How do short, medium and long trips differ? | `CASE WHEN` |
| Q6 | Which days beat the average daily revenue? | Scalar **subquery** over a derived table |
| Q7 | What are the top 3 revenue zones in each borough? | **CTE** + `RANK() OVER (PARTITION BY …)` |
| Q8 | How does tipping vary by payment method? | Conditional aggregation |
| Q9 | Weekday vs. weekend demand? | `is_weekend` flag + `COUNT(DISTINCT)` |
| Q10 | Daily revenue with a 7-day moving average and temperature | CTE + **window frame** `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` |

---

## 7. Key Findings

- **Revenue is stable across the quarter** — roughly $131K–$133K per month in the sample.
- **Airports dominate revenue.** JFK and LaGuardia rank #1 and #2 in pickup revenue despite fewer trips than several Manhattan zones, because their trips are much longer.
- **Distance drives price and tips.** Trips over 5 miles average about **$49** in fare versus about **$10** for trips under 2 miles.
- **Short trips are the majority** — over half of all trips are under 2 miles.
- **Tipping depends on payment type.** About **95 %** of credit-card trips include a tip, while cash trips show **no tips** — cash tips are simply not recorded in the TLC data, so this is a data-capture artifact, not a behavior.
- **Weather has a small effect on daily trip counts in this sample** (≈154–161 trips/day across all conditions), which is not enough to claim a causal relationship.

---

## 8. Validation & Data Integrity

Section 5 of the notebook verifies the warehouse automatically:

| Check | Method |
| :--- | :--- |
| Row counts of all 6 tables | `UNION ALL` summary query |
| Foreign keys are enforced | `PRAGMA foreign_keys` must return `1` |
| Zero FK violations | `PRAGMA foreign_key_check` must return no rows |
| No orphan keys in either fact table | Explicit `LEFT JOIN … IS NULL` checks per FK |
| Declared grain holds | `COUNT(*) − COUNT(DISTINCT key) = 0` for every table |
| Weather fact is complete | One weather row per calendar date |

Failures raise `AssertionError`, so a broken load cannot pass silently.

---

## 9. Design Decisions

- **Surrogate keys** on all dimensions decouple the warehouse from source identifiers (e.g. TLC `LocationID`).
- **`date_key` as `YYYYMMDD` integer** — human-readable, sortable and the standard warehouse convention.
- **Two facts, one conformed date dimension** — enables cross-process analysis (trips × weather) without duplicating weather columns into the trip fact.
- **Weather as its own fact (not a trip attribute)** — weather is measured daily, so storing it per trip would repeat it ~160× per day and mix grains.
- **Idempotent load** — the warehouse file is deleted and rebuilt on every run, so results are always reproducible.
- **Foreign keys enforced at connection level** via a SQLAlchemy `connect` event, because SQLite ignores FK constraints by default.
- **Fixed sampling seed** (`random_state=42`) for reproducible results.

---

## 10. Limitations & Future Work

**Limitations**
- Data is a **15,000-trip sample** from one quarter; results should not be generalized to all of NYC.
- Weather comes from **one station** (Central Park) and is applied city-wide.
- Daily weather is too coarse to capture hourly effects (e.g. a rain shower at rush hour).
- Weather category rules (e.g. ≤ 2 °C = `Cold`) are heuristic.

**Future work**
- Scale to the full dataset (tens of millions of rows) on PostgreSQL / DuckDB / a cloud warehouse.
- Add `dim_time` (hour of day) and hourly weather for rush-hour analysis.
- Add taxi **zone geometries** for map visualizations.
- Orchestrate the pipeline with Airflow / Prefect and add data-quality tests (Great Expectations / dbt).
- Build a BI dashboard (Power BI, Tableau or Streamlit) on top of the star schema.
- Model SCD Type 2 for slowly changing dimensions.

---

## 11. How to Run

```bash
# 1. Clone the repository
git clone <repo-url>
cd <repo-folder>

# 2. (Recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook nyc_taxi_project.ipynb
```

In Jupyter choose **Kernel → Restart & Run All**. The notebook will:

1. Load (or download, if missing) the 3 sources
2. Clean and transform the data
3. Build and load the star schema into `nyc_taxi_dwh.db` (generated, git-ignored)
4. Run the 10 analytical queries
5. Run the validation checks

---

## 12. Repository Structure

```
├── nyc_taxi_project.ipynb   # Full pipeline with saved outputs
├── taxi_trips.csv           # Source 1 — CSV
├── taxi_zones.json          # Source 2 — JSON
├── weather_source.db        # Source 3 — SQLite
├── requirements.txt         # Python dependencies
├── README.md
├── LICENSE                  # MIT
└── .gitignore               # Excludes the generated warehouse DB
```

---

## Data Credits
NYC Taxi & Limousine Commission (TLC) · NYC Open Data · NOAA National Centers for Environmental Information (NCEI)

## License
Released under the [MIT License](LICENSE).
