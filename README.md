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
| 📅 Last Sync | 2026-12-01 23:43 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Momentum Analysis with Window Functions
  _Using ASX 200 historical price data, calculate a 20-day moving average and identify momentum shifts. Write a query that uses window functions (ROW_NUMBER, LAG, RANK) to: (1) rank stocks by daily percentage change, (2) calculate the 20-day moving average of closing price for each stock, (3) flag rows where price crosses above/below the moving average, (4) identify the top 10 stocks with highest momentum (largest positive change from their 50-day low). Return: stock_code, date, close_price, moving_avg_20day, momentum_flag, momentum_rank. Bonus: use a CTE to pre-calculate the 50-day low per stock._
  📦 Dataset: `ASX 200 historical prices — Kaggle`
  📁 Submit as: `quest1_2026-12-01.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Aggregation Pipeline
  _Download NSW Road Crash Data (contains crash records with vehicle and casualty info). Write a Python/pandas script to: (1) load the CSV, identify and handle missing values (document strategy per column), (2) clean datetime columns and extract year/month/day_of_week, (3) standardise severity_level categories (handle typos/inconsistencies), (4) remove duplicate records based on crash_id, (5) aggregate crashes by local_government_area and severity, (6) export cleaned dataset to a new CSV with naming convention 'nsw_crashes_cleaned_YYYYMMDD.csv'. Output a summary report showing row count before/after cleaning, missing value patterns, and top 5 LGAs by crash frequency._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-01.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Hotspot Detection Pipeline
  _Build an end-to-end data engineering pipeline using Australian Weather observations data: (1) Python: load weather CSV (temperature, rainfall, location, date), clean data (handle missing temps, validate coordinate ranges), and export to a SQLite database with schema: weather_station (station_id, name, lat, lon), observations (station_id, date, temp_max, temp_min, rainfall_mm). (2) SQL: query the database to identify 'hotspot' stations—those with temperature >35°C on more than 10 days in the last month, ranked by frequency. Use a CTE to calculate rolling 7-day average temperature per station. (3) Python: read SQL results back into pandas, create a summary report (station name, days_above_35c, avg_temp_7day) and export as CSV. Include data validation checks (temp range -20 to 50°C) throughout the pipeline._
  📦 Dataset: `Australian Weather observations — Bureau of Meteorology / Kaggle (jsphyg)`
  📁 Submit as: `quest3_2026-12-01.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
