# ⚡ [ SYSTEM STATUS: ONLINE ]

### 👤 PLAYER: Vrab0001
### 🌏 REGION: Australia

---

<!-- VRAB_SYSTEM_STATS_START -->
**Status:** IDLE 🔴

| Stat | Value |
|------|-------|
| 🎖️ Title | Data Cadet |
| ⚡ Level | 1 |
| 💠 Total XP | 9  |
| 📅 Last Sync | 2026-12-04 09:35 AEDT |

**XP Progress:** `██████████████████░░ 9/10 XP`

### 🛠️ SKILLS UNLOCKED
- 🗄️ **SQL**
- 🧹 **Data Cleaning**
- 🏗️ **Data Modelling**
- 🐍 **Python**
<!-- VRAB_SYSTEM_STATS_END -->

---

### 📜 DAILY QUEST LOG

<!-- VRAB_QUESTS_START -->
- [ ] 🗄️ **SQL Quest:** ASX 200 Momentum Rankings with Window Functions
  _Using ASX 200 historical price data, calculate a 30-day rolling average price for each stock, then rank stocks by their current price relative to this rolling average (momentum score). Use window functions ROW_NUMBER() and LAG() to identify the top 10 momentum gainers and the bottom 10 momentum losers on the most recent trading date. Output should include stock symbol, current price, 30-day rolling average, momentum score, and rank within each group (gainers vs losers). This requires nested window functions and CTEs for intermediate calculations._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-04.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning and Aggregation
  _Download NSW Road Crash Data and perform the following: (1) Handle missing values in injury severity and crash type columns by imputing with mode; (2) Standardise datetime columns to ISO 8601 format; (3) Create a new feature 'crash_hour' extracted from crash time; (4) Remove duplicate rows based on crash ID; (5) Filter for crashes only in 2024-2025; (6) Generate a summary CSV showing crash frequency by local government area (LGA), severity level, and hour of day. Output a cleaned dataset and a summary statistics file with row counts before/after cleaning._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-04.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Data ETL Pipeline: Temperature Anomaly Detection
  _Build an end-to-end pipeline: (1) Use Python/pandas to fetch or load Australian Bureau of Meteorology weather observations (temperature, rainfall, location); (2) Clean the data by removing outliers (temperatures >50°C or <-20°C assumed sensor errors), handling missing dates, and normalising station names; (3) Create a SQLite database with two tables: 'weather_raw' (cleaned observations) and 'weather_summary' (pre-aggregated); (4) Write SQL queries to calculate 10-year rolling average temperatures by state and identify anomalies (days where actual temp deviated >3 standard deviations from the rolling mean); (5) Export anomaly results to CSV with date, location, actual temperature, and expected range. This integrates Python ETL, pandas transformations, SQL aggregations, and statistical analysis._
  📦 Dataset: `Australian Weather Observations — Bureau of Meteorology / Kaggle (jsphyg)`
  📁 Submit as: `quest3_2026-12-04.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
