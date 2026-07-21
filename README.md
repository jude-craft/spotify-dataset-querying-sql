# Spotify Dataset Querying & Query Optimization

**Project Category:** Advanced SQL · Data Engineering
**Database:** PostgreSQL · **Dataset size:** ~20,590 tracks × 24 attributes

<p align="center">
  <img src="images/spotify2.webp" alt="Spotify" width="480">
</p>

> An end-to-end SQL project that takes a raw Spotify dataset from CSV to a queryable
> PostgreSQL table, performs exploratory data analysis and cleaning, answers 13
> analytical questions across **easy / medium / advanced** difficulty, and finishes
> with a hands-on **query-optimization** study using indexing and `EXPLAIN ANALYZE`.

[Get the dataset on Kaggle](https://www.kaggle.com/datasets/sanjanchaudhari/spotify-dataset)

---

##  Table of Contents
1. [Overview](#-overview)
2. [Project Structure](#-project-structure)
3. [Dataset & Schema](#-dataset--schema)
4. [Exploratory Data Analysis & Cleaning](#-exploratory-data-analysis--cleaning)
5. [Analytical Questions & Solutions](#-analytical-questions--solutions)
6. [Query Optimization](#-query-optimization)
7. [Key Insights](#-key-insights)
8. [Tech Stack](#-tech-stack)
9. [How to Run](#-how-to-run)
10. [Next Steps](#-next-steps)

---

## Overview

This project analyzes a denormalized Spotify dataset containing audio features
(danceability, energy, loudness, …) and engagement metrics (views, likes, comments,
streams) for thousands of tracks. The workflow is intentionally structured like a
real data-engineering task:

| Stage | What happens |
|-------|--------------|
| **1. Schema design** | Define a typed table (`spotify`) with 24 columns. |
| **2. Load** | Import the cleaned CSV into PostgreSQL. |
| **3. EDA & cleaning** | Inspect row counts, distinct values, and remove invalid records. |
| **4. Analysis** | Answer 13 questions of increasing SQL complexity. |
| **5. Optimization** | Profile a query, add an index, and measure the speedup. |

The goal is to practice production-grade SQL — DDL, aggregations, subqueries, CTEs,
window functions — and to demonstrate **measurable** performance tuning.

---

## 🗂 Project Structure

```
spotify-dataset-querying/
├── README.md                       # You are here
├── spotify-querying.sql            # All DDL, EDA, and analytical queries
├── dataset/
│   └── spotify_cleaned_dataset.csv # Source data (~20,590 rows)
└── images/
    ├── spotify2.webp                       # Project banner
    ├── spotify_explain_before_index.png    # EXPLAIN plan (no index)
    ├── spotify_explain_after_index.png     # EXPLAIN plan (with index)
    ├── spotify_graphical view 1.png        # Graphical plan — with index
    ├── spotify_graphical view 2.png        # Graphical plan — sequential scan
    └── spotify_graphical view 3.png        # Node analysis tree
```

---

##  Dataset & Schema

The dataset is **denormalized** — each row is a single track with its artist, album,
audio features, and YouTube/Spotify engagement metrics all in one place.

```sql
DROP TABLE IF EXISTS spotify;
CREATE TABLE spotify (
    artist            VARCHAR(255),
    track             VARCHAR(255),
    album             VARCHAR(255),
    album_type        VARCHAR(50),
    danceability      FLOAT,
    energy            FLOAT,
    loudness          FLOAT,
    speechiness       FLOAT,
    acousticness      FLOAT,
    instrumentalness  FLOAT,
    liveness          FLOAT,
    valence           FLOAT,
    tempo             FLOAT,
    duration_min      FLOAT,
    title             VARCHAR(255),
    channel           VARCHAR(255),
    views             FLOAT,
    likes             BIGINT,
    comments          BIGINT,
    licensed          BOOLEAN,
    official_video    BOOLEAN,
    stream            BIGINT,
    energy_liveness   FLOAT,
    most_playedon     VARCHAR(50)
);
```

**Column groups**

| Group | Columns |
|-------|---------|
| Identity | `artist`, `track`, `album`, `album_type`, `title`, `channel` |
| Audio features | `danceability`, `energy`, `loudness`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `duration_min`, `energy_liveness` |
| Engagement | `views`, `likes`, `comments`, `stream` |
| Flags / meta | `licensed`, `official_video`, `most_playedon` |

---

##  Exploratory Data Analysis & Cleaning

Before analysis, the data is profiled and cleaned:

```sql
-- Size of the dataset
SELECT COUNT(*) FROM spotify;

-- How many unique albums?
SELECT COUNT(DISTINCT album) FROM spotify;

-- Which platforms appear in most_playedon?
SELECT DISTINCT most_playedon FROM spotify;

-- Inspect and remove invalid tracks (0-minute duration)
SELECT * FROM spotify WHERE duration_min = 0;
DELETE FROM spotify WHERE duration_min = 0;
```

> **Cleaning rule:** tracks with `duration_min = 0` are treated as corrupt/placeholder
> rows and removed so aggregate metrics aren't skewed.

---

## Analytical Questions & Solutions

The 13 questions are grouped by difficulty. Each is solved in
[`spotify-querying.sql`](spotify-querying.sql).

### 🟢 Easy

**Q1. Retrieve the names of all tracks with more than 1 billion streams.**
```sql
SELECT track FROM spotify
WHERE stream > 1000000000;
```

**Q2. List all albums with their respective artists.**
```sql
SELECT DISTINCT album, artist
FROM spotify;
```

**Q3. Total number of comments for tracks where `licensed = TRUE`.**
```sql
SELECT SUM(comments) AS total_comments
FROM spotify
WHERE licensed = TRUE;
```

**Q4. Find all tracks that belong to the album type `single`.**
```sql
SELECT track FROM spotify
WHERE album_type = 'single';
```

**Q5. Count the total number of tracks by each artist.**
```sql
SELECT artist, COUNT(track) AS total_tracks
FROM spotify
GROUP BY artist
ORDER BY total_tracks DESC;
```

### 🟡 Medium

**Q1. Average danceability of tracks in each album.**
```sql
SELECT album, AVG(danceability) AS average_danceability
FROM spotify
GROUP BY album
ORDER BY average_danceability DESC;
```

**Q2. Top 5 tracks with the highest energy values.**
```sql
SELECT track, MAX(energy) AS maximum_energy
FROM spotify
GROUP BY track
ORDER BY maximum_energy DESC
LIMIT 5;
```

**Q3. Tracks with their views and likes where `official_video = TRUE`.**
```sql
SELECT track,
       SUM(views) AS total_views,
       SUM(likes) AS total_likes
FROM spotify
WHERE official_video = TRUE
GROUP BY track
ORDER BY total_views DESC;
```

**Q4. Total views of all tracks for each album.**
```sql
SELECT album, track, SUM(views) AS total_views
FROM spotify
GROUP BY album, track
ORDER BY total_views DESC;
```

**Q5. Tracks streamed on Spotify more than on YouTube.**
```sql
SELECT * FROM (
    SELECT track,
           COALESCE(SUM(CASE WHEN most_playedon = 'Youtube' THEN stream END), 0) AS streamed_on_youtube,
           COALESCE(SUM(CASE WHEN most_playedon = 'Spotify' THEN stream END), 0) AS streamed_on_spotify
    FROM spotify
    GROUP BY track
) AS t1
WHERE streamed_on_spotify > streamed_on_youtube
  AND streamed_on_youtube <> 0;
```

### 🔴 Advanced

**Q1. Top 3 most-viewed tracks per artist (window function).**
```sql
WITH ranking_artist AS (
    SELECT artist, track,
           SUM(views) AS total_view,
           DENSE_RANK() OVER (
               PARTITION BY artist
               ORDER BY SUM(views) DESC
           ) AS rank
    FROM spotify
    GROUP BY artist, track
)
SELECT * FROM ranking_artist
WHERE rank <= 3;
```

**Q2. Tracks whose liveness is above the average (subquery).**
```sql
SELECT track FROM spotify
WHERE liveness > (SELECT AVG(liveness) FROM spotify);
```

**Q3. Energy range (max − min) per album using a CTE.**
```sql
WITH cte AS (
    SELECT album,
           MAX(energy) AS highest_energy,
           MIN(energy) AS lowest_energy
    FROM spotify
    GROUP BY album
)
SELECT album,
       highest_energy - lowest_energy AS energy_difference
FROM cte
ORDER BY energy_difference DESC;
```

>  **Ideas for extension** (not yet implemented in the SQL file):
> tracks where the energy-to-liveness ratio > 1.2, and a cumulative sum of likes
> ordered by views using window functions. These are natural next queries to add.

---

## Query Optimization

To demonstrate performance tuning, we profiled a filtered lookup on `artist`
(with a sort + limit) using `EXPLAIN ANALYZE`, added an index, and re-measured.

### Step 1 — Baseline (before index)

Without an index, PostgreSQL performs a **Sequential Scan** across the whole table,
discarding tens of thousands of rows with a filter.

<p align="center">
  <img src="images/spotify_explain_before_index.png" alt="EXPLAIN plan before index — sequential scan" width="820">
</p>

| Metric | Value |
|--------|-------|
| Scan type |  Seq Scan on `spotify` |
| Rows removed by filter | 20,592 |
| Planning time | 0.162 ms |
| **Execution time** | **5.747 ms** |

### Step 2 — Create the index

```sql
CREATE INDEX artist_index ON spotify (artist);
```

### Step 3 — After index

With the index, PostgreSQL switches to a **Bitmap Index Scan**, touching only the
matching rows.

<p align="center">
  <img src="images/spotify_explain_after_index.png" alt="EXPLAIN plan after index — bitmap index scan" width="820">
</p>

| Metric | Value |
|--------|-------|
| Scan type |  Bitmap Index Scan using `artist_index` |
| Rows removed by filter | 9 |
| Planning time | 0.152 ms |
| **Execution time** | **0.153 ms** |

### Result

> **Execution time dropped from ~5.75 ms → 0.15 ms — roughly a 37× speedup**
> for this query, simply by indexing the filtered column.

### Visual execution plans (pgAdmin)

<table>
  <tr>
    <td align="center"><b>Before — Sequential Scan</b></td>
    <td align="center"><b>After — Index Scan</b></td>
  </tr>
  <tr>
    <td><img src="images/spotify_graphical%20view%202.png" alt="Graphical plan without index"></td>
    <td><img src="images/spotify_graphical%20view%201.png" alt="Graphical plan with artist_index"></td>
  </tr>
</table>

<p align="center">
  <img src="images/spotify_graphical%20view%203.png" alt="Node-by-node analysis showing Bitmap Index Scan using artist_index" width="820">
  <br><i>Node-by-node analysis confirming the planner uses <code>artist_index</code>.</i>
</p>

---

## Key Insights

- **Indexing matters:** a single-column index turned a full-table scan into a
  targeted lookup and cut execution time by ~37×.
- **Window functions** (`DENSE_RANK`) make per-artist "top-N" ranking concise and fast.
- **CTEs and subqueries** keep advanced logic (energy ranges, above-average liveness)
  readable and composable.
- **Data cleaning first:** removing zero-duration rows prevents skewed aggregates
  before any analysis runs.

---

## 🛠 Tech Stack

- **Database:** PostgreSQL
- **SQL techniques:** DDL, DML, aggregations, `CASE`, subqueries, CTEs, window functions, indexing
- **Profiling:** `EXPLAIN ANALYZE`, pgAdmin graphical explain
- **Tooling:** pgAdmin 4 (or any SQL client)

---

## ▶How to Run

1. **Install** PostgreSQL and pgAdmin 4.
2. **Create a database** and run the DDL at the top of
   [`spotify-querying.sql`](spotify-querying.sql) to build the `spotify` table.
3. **Load the data** from [`dataset/spotify_cleaned_dataset.csv`](dataset/spotify_cleaned_dataset.csv):
   ```sql
   \copy spotify FROM 'dataset/spotify_cleaned_dataset.csv' DELIMITER ',' CSV HEADER;
   ```
4. **Run the EDA/cleaning** statements, then execute the analytical queries.
5. **Reproduce the optimization** by running the `EXPLAIN ANALYZE` query, creating
   `artist_index`, and comparing the plans.

---

##  Next Steps

- Implement the two remaining advanced queries (energy-to-liveness ratio, cumulative likes).
- Add composite indexes for multi-column filters and re-profile.
- Build a **Power BI / Tableau** dashboard on the query results.
- Normalize the dataset into `artists`, `albums`, and `tracks` tables and compare join performance.

---

##  License

This project is licensed under the **MIT License**.
