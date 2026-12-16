# Cricket Analytics on Snowflake

An end-to-end Snowflake data pipeline that turns nested **Cricsheet-style JSON match files** into a star-schema analytics model. It uses a layered architecture (LAND → RAW → CLEAN → CONSUMPTION), semi-structured data handling with `LATERAL FLATTEN`, streams and tasks for incremental processing, and reconciliation checks that validate scores.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Repository Structure](#repository-structure)
5. [Pipeline Walkthrough](#pipeline-walkthrough)
6. [Data Model](#data-model)
7. [Automation with Streams and Tasks](#automation-with-streams-and-tasks)
8. [Data Quality and Reconciliation](#data-quality-and-reconciliation)
9. [Challenges and Solutions](#challenges-and-solutions)
10. [Known Issues and Improvements](#known-issues-and-improvements)
11. [How to Run](#how-to-run)

---

## Project Overview
The source is about 2,400 JSON match files (the raw-load script expects 2,411). Each file holds match metadata, teams and players, innings, overs, ball-by-ball deliveries, extras and wickets. The pipeline preserves the raw files, flattens the nested structures into relational tables, and builds dimensions and facts for reporting on match outcomes, scorecards, player and team performance, venues and toss decisions.

## Architecture
Internal Stage (JSON files)
│ COPY INTO
▼
LAND → file format + internal stage
RAW → MATCH_RAW_TBL (META / INFO / INNINGS + file lineage)
│ Streams (append-only)
▼
CLEAN → MATCH_DETAIL_CLEAN, PLAYER_CLEAN_TBL, DELIVERY_CLEAN_TBL
│ Tasks
▼
CONSUMPTION → DATE / TEAM / PLAYER / VENUE / MATCH_TYPE / REFEREE dims
MATCH_FACT, DELIVERY_FACT


## Tech Stack
- Snowflake (SQL, VARIANT/OBJECT/ARRAY, `LATERAL FLATTEN`)
- Internal stages and `COPY INTO`
- Streams and tasks
- Cricsheet JSON as the source format

## Repository Structure
├── 01_schema_and_landing.sql
├── 02_raw_ingestion.sql
├── 03_1_clean_match_detail.sql
├── 03_2_clean_player.sql
├── 03_3_clean_delivery.sql
├── 04_data_quality_checks.sql
├── 05_consumption_model.sql
├── 05_1_date_dimension.sql
├── 06_fact_population.sql
├── 07_streams_and_tasks.sql
└── README.md

(Rename the files to match your repo.)

## Pipeline Walkthrough

### 1. Landing setup
- Creates the `CRICKET` database and four schemas: `LAND`, `RAW`, `CLEAN`, `CONSUMPTION`.
- Defines `MY_JSON_FORMAT` (`TYPE = JSON`, `STRIP_OUTER_ARRAY = TRUE`) and the internal stage `MY_STG`.
- Validates the stage by reading a sample file directly (`T.$1:META`, `INFO`, `INNINGS`).

### 2. Raw ingestion
- `MATCH_RAW_TBL` is a transient table that stores `META` (OBJECT), `INFO` (VARIANT) and `INNINGS` (ARRAY).
- It keeps lineage columns: file name, row number, content hash key and last-modified timestamp.
- `COPY INTO` loads all files under the stage path with `ON_ERROR = CONTINUE`.

### 3. Clean layer

| Table | Grain | How it's built |
|---|---|---|
| `MATCH_DETAIL_CLEAN` | One row per match | Typed fields from `INFO`: event, date parts, format, season, venue, city, teams, outcome, winner, toss winner and decision |
| `PLAYER_CLEAN_TBL` | One row per player per match file | Two `LATERAL FLATTEN` calls over `INFO:players` (team → player array) |
| `DELIVERY_CLEAN_TBL` | One row per delivery | Flatten innings → overs → deliveries, plus extras and wickets with `OUTER => TRUE` |

### 4. Consumption layer
- **Dimensions:** `DATE_DIM`, `TEAM_DIM`, `PLAYER_DIM`, `VENUE_DIM`, `MATCH_TYPE_DIM`, `REFEREE_DIM`.
- **Facts:** `MATCH_FACT` (one row per match, with Team A and Team B measures) and `DELIVERY_FACT` (one row per ball).
- `MATCH_FACT` has role-playing team keys: Team A, Team B, toss winner and match winner.
- `DATE_DIM` is generated from a date-range helper table.

## Data Model
DATE_DIM VENUE_DIM MATCH_TYPE_DIM REFEREE_DIM
\ | | /
TEAM_DIM ─────────────► MATCH_FACT ◄──────────────────────
│ │
▼ ▼
PLAYER_DIM ───────────► DELIVERY_FACT


## Automation with Streams and Tasks
- **Streams:** Three append-only streams on `MATCH_RAW_TBL`, one each for the match, player and delivery transformations. Each has its own offset, so the three clean loads don't consume each other's data.
- **Task graph:** A root task loads JSON into raw on a 10-minute schedule. Child tasks run after their parents, in this order:

LOAD_JSON_TO_RAW (every 10 min)
→ LOAD_TO_CLEAN_MATCH → LOAD_TO_CLEAN_PLAYER → LOAD_TO_CLEAN_DELIVERY
→ LOAD_TO_TEAM_DIM / LOAD_TO_PLAYER_DIM / LOAD_TO_VENUE_DIM
→ LOAD_MATCH_FACT → LOAD_DELIVERY_FACT


- Tasks use `WHEN SYSTEM$STREAM_HAS_DATA(...)` to skip runs when there is nothing new.
- Dimension loads use `MINUS` to insert only new members.
- Tasks are resumed from the downstream tasks up to the root task.

## Data Quality and Reconciliation
- Pick a match and view its row in `MATCH_DETAIL_CLEAN`.
- Total batter runs per batter and team from `DELIVERY_CLEAN_TBL`.
- **Team total check:** `SUM(batter runs) + SUM(extras)` per team must equal the innings score in the source.
- Dimension checks: duplicate venue/city pairs, and `COUNT(*)` vs `COUNT(DISTINCT FULL_DT)` in `DATE_DIM`.
- Lineage columns trace every row back to its source file.

## Challenges and Solutions

| Challenge | Approach |
|---|---|
| Deeply nested JSON with several grains (match, player, delivery) | Layered design with separate clean tables per grain |
| Optional extras and wickets dropping rows when flattened | `LATERAL FLATTEN(..., OUTER => TRUE)` |
| Full refreshes were inefficient | Append-only streams plus tasks for incremental loads |
| A stream is consumed once it is read | Separate streams per downstream consumer |
| Natural keys vs surrogate keys | Lookups from clean tables to dimension keys during fact loads |
| Matches without a winner, city or referee | `CASE` standardization, with Unknown/NA dimension members as the better fix |

## Known Issues and Improvements
- **Match key.** `MATCH_TYPE_NUMBER` is used as the match key, but it is not unique per match. Use the file hash (`STG_FILE_HASHKEY`) or a generated match ID for primary and foreign keys.
- **Delivery grain.** Flattening both extras and wickets can multiply delivery rows. Flatten only wickets (with `OUTER => TRUE`) or model them separately, and add a delivery business key (match, innings, over, ball).
- **Data types.** `RUNS` and `EXTRAS` are stored as `TEXT`. Cast to `INT` or use `TRY_TO_NUMBER`.
- **Hardcoded values.** `MATCH_FACT` uses 50 overs and 6 balls per over, with fours and sixes set to 0. Derive them from `INFO:overs` and the delivery data.
- **Over numbering.** Make the zero-based vs one-based convention consistent.
- **Joins that drop rows.** Inner joins on winner and city drop tied or no-result matches and matches with a null city. Use `COALESCE(M.CITY, 'NA')` and Unknown dimension members.
- **Delivery fact task.** It anti-joins against `MATCH_FACT`, which removes every row. Anti-join against `DELIVERY_FACT` on a unique delivery key instead. Its insert also needs an `EXTRA_TYPE` column on the target table.
- **Stream consumption.** The dimension tasks check a stream that the clean-delivery task has already consumed. Use dedicated streams on the clean tables.
- **Typos.** Fix `MATACH_RESULT`, `LATTITUDE`, `BOWER_ID` and `TEAN_DIM`.
- **Player dimension.** Resolving players by name alone is ambiguous. Use a player business key or a player-team bridge.
- **Referee model.** One referee per match can't represent several officials. Use a match-official bridge table.
- **Safe reruns.** `CREATE OR REPLACE` drops data on reruns. Prefer `MERGE` or a file-hash check.

## How to Run
1. Run the landing script, then upload the JSON files to `@CRICKET.LAND.MY_STG/CRICKET/JSON/`.
2. Run the raw ingestion script and check that the row count matches the file count.
3. Run the clean-layer scripts, then the data quality checks.
4. Create the consumption tables, load the dimensions and the date dimension, then load the facts.
5. Create the streams and tasks, grant task privileges, and resume the tasks from child to root.

## Interview Summary
> Built a Snowflake pipeline for nested cricket JSON: staged files, loaded them into a raw VARIANT/OBJECT/ARRAY table with file lineage, flattened them into match, player and delivery tables, modeled a star schema, automated incremental loads with streams and tasks, and reconciled batter runs plus extras against team totals.


- Tasks use `WHEN SYSTEM$STREAM_HAS_DATA(...)` to skip runs when there is nothing new.
- Dimension loads use `MINUS` to insert only new members.
- Tasks are resumed from the downstream tasks up to the root task.

## Data Quality and Reconciliation
- Pick a match and view its row in `MATCH_DETAIL_CLEAN`.
- Total batter runs per batter and team from `DELIVERY_CLEAN_TBL`.
- **Team total check:** `SUM(batter runs) + SUM(extras)` per team must equal the innings score in the source.
- Dimension checks: duplicate venue/city pairs, and `COUNT(*)` vs `COUNT(DISTINCT FULL_DT)` in `DATE_DIM`.
- Lineage columns trace every row back to its source file.

## Challenges and Solutions

| Challenge | Approach |
|---|---|
| Deeply nested JSON with several grains (match, player, delivery) | Layered design with separate clean tables per grain |
| Optional extras and wickets dropping rows when flattened | `LATERAL FLATTEN(..., OUTER => TRUE)` |
| Full refreshes were inefficient | Append-only streams plus tasks for incremental loads |
| A stream is consumed once it is read | Separate streams per downstream consumer |
| Natural keys vs surrogate keys | Lookups from clean tables to dimension keys during fact loads |
| Matches without a winner, city or referee | `CASE` standardization, with Unknown/NA dimension members as the better fix |

## Known Issues and Improvements
- **Match key.** `MATCH_TYPE_NUMBER` is used as the match key, but it is not unique per match. Use the file hash (`STG_FILE_HASHKEY`) or a generated match ID for primary and foreign keys.
- **Delivery grain.** Flattening both extras and wickets can multiply delivery rows. Flatten only wickets (with `OUTER => TRUE`) or model them separately, and add a delivery business key (match, innings, over, ball).
- **Data types.** `RUNS` and `EXTRAS` are stored as `TEXT`. Cast to `INT` or use `TRY_TO_NUMBER`.
- **Hardcoded values.** `MATCH_FACT` uses 50 overs and 6 balls per over, with fours and sixes set to 0. Derive them from `INFO:overs` and the delivery data.
- **Over numbering.** Make the zero-based vs one-based convention consistent.
- **Joins that drop rows.** Inner joins on winner and city drop tied or no-result matches and matches with a null city. Use `COALESCE(M.CITY, 'NA')` and Unknown dimension members.
- **Delivery fact task.** It anti-joins against `MATCH_FACT`, which removes every row. Anti-join against `DELIVERY_FACT` on a unique delivery key instead. Its insert also needs an `EXTRA_TYPE` column on the target table.
- **Stream consumption.** The dimension tasks check a stream that the clean-delivery task has already consumed. Use dedicated streams on the clean tables.
- **Typos.** Fix `MATACH_RESULT`, `LATTITUDE`, `BOWER_ID` and `TEAN_DIM`.
- **Player dimension.** Resolving players by name alone is ambiguous. Use a player business key or a player-team bridge.
- **Referee model.** One referee per match can't represent several officials. Use a match-official bridge table.
- **Safe reruns.** `CREATE OR REPLACE` drops data on reruns. Prefer `MERGE` or a file-hash check.

## How to Run
1. Run the landing script, then upload the JSON files to `@CRICKET.LAND.MY_STG/CRICKET/JSON/`.
2. Run the raw ingestion script and check that the row count matches the file count.
3. Run the clean-layer scripts, then the data quality checks.
4. Create the consumption tables, load the dimensions and the date dimension, then load the facts.
5. Create the streams and tasks, grant task privileges, and resume the tasks from child to root.

## Interview Summary
> Built a Snowflake pipeline for nested cricket JSON: staged files, loaded them into a raw VARIANT/OBJECT/ARRAY table with file lineage, flattened them into match, player and delivery tables, modeled a star schema, automated incremental loads with streams and tasks, and reconciled batter runs plus extras against team totals.

