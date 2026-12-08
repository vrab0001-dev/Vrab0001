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
| 📅 Last Sync | 2026-12-08 19:52 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Volatility Rankings with Window Functions
  _Using ASX 200 historical prices data, calculate the 30-day rolling standard deviation of daily returns for each stock using window functions. Rank stocks by volatility within each month using ROW_NUMBER(). Then use a CTE to identify the top 5 most volatile stocks overall and show their volatility trend across the last 6 months. Expected output: a table with stock symbol, month, volatility rank, 30-day rolling std dev, and trend indicator (up/down/stable)._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-08.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning and Aggregation Pipeline
  _Download NSW Road Crash Data and build a Python script using pandas that: (1) loads the CSV, (2) handles missing values in injury_level and crash_type columns by researching common patterns, (3) standardises date formats, (4) removes duplicate crash records based on crash_id, (5) creates new features: day_of_week, hour_of_day from datetime, severity_category (grouped from injury counts), (6) exports a cleaned dataset to CSV. Write clear comments explaining each transformation step. Expected output: a cleaned CSV with no missing critical values and 2-3 new engineered features._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-08.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Anomaly Detection Pipeline
  _Build an end-to-end pipeline combining Python and SQL: (1) In Python, use pandas to load Australian Bureau of Meteorology weather observations (temperature, rainfall, pressure), handle missing values, and calculate 7-day rolling averages. Export to a temporary CSV. (2) Load that CSV into SQLite or your preferred database. (3) Write a SQL query using CTEs and window functions to identify temperature anomalies: flag any day where temperature deviates >2 standard deviations from the 30-day rolling mean, grouped by location and month. (4) Return a report showing location, date, observed_temp, rolling_mean, z_score, and anomaly_flag. Expected output: a SQL result set with anomalies ranked by severity (z_score DESC) across all locations._
  📦 Dataset: `Australian Weather Observations — Bureau of Meteorology / Kaggle (jsphyg)`
  📁 Submit as: `quest3_2026-12-08.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
