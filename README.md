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
| 📅 Last Sync | 2026-12-05 15:58 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day rolling average price and identify momentum shifts. For each stock, use ROW_NUMBER() to rank days by closing price within each stock partition, then LAG() to compare current closing price against the previous day. Create a CTE to filter only stocks where the price increased for 3+ consecutive days. Output: stock_code, date, closing_price, days_consecutive_increase, and percentage_gain_over_period. Sort by percentage_gain descending._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-05.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleanup & Feature Engineering
  _Download NSW Road Crash Data (available from NSW government open data). Load the CSV into pandas. Handle missing values in columns like 'Speed_zone', 'Weather', and 'Lighting_condition' by researching typical distributions and imputing sensibly (not just dropping rows). Create new features: (1) hour_of_day extracted from crash_time, (2) is_night_time (true if between 20:00-06:00), (3) severity_score (ordinal encoding: fatal=4, serious=3, other=2, non-injury=1). Remove duplicate rows based on crash_id. Export cleaned data to a new CSV with descriptive column names (snake_case). Document any assumptions made in comments._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-05.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Trends ETL Pipeline
  _Build a mini ETL pipeline using Australian weather observations data. (1) Python: Load weather CSV from Bureau of Meteorology dataset (available via Kaggle or BoM), clean temperature and rainfall columns (handle missing values, convert units if needed), and filter for the last 12 months. Save to a SQLite database with schema: CREATE TABLE weather (station_id, state, date, temp_max, temp_min, rainfall_mm). (2) SQL: Query the database to find the top 5 stations by average max temperature in the last 90 days, then use a CTE to calculate the temperature anomaly (actual - 30-year average) for each. If 30-year average isn't in the dataset, use the overall average in your dataset as baseline. Output: station_id, state, avg_temp_90d, anomaly_degrees, rank. (3) Validation: Write a Python script to verify record counts match between CSV input and database, and generate a summary report._
  📦 Dataset: `Australian Weather Observations — Bureau of Meteorology (Kaggle: jsphyg) or BoM`
  📁 Submit as: `quest3_2026-12-05.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
