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
| 📅 Last Sync | 2026-12-13 21:34 AEDT |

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
  _Using ASX 200 historical price data, calculate the 30-day rolling standard deviation of daily returns for each stock using window functions. Rank stocks by volatility within each month using ROW_NUMBER() and RANK(). Filter for stocks that appeared in the top 10 most volatile in at least 2 months during the dataset period. Expected output: stock_code, month, volatility_rank, rolling_std_dev, appearance_count. Use a CTE to calculate daily returns (percentage change from previous close), then another CTE for 30-day rolling std dev, then final query with window functions to rank and filter._
  📦 Dataset: `ASX 200 historical prices — Kaggle`
  📁 Submit as: `quest1_2026-12-13.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning and Feature Engineering
  _Download NSW Road Crash Data and perform comprehensive data cleaning: handle missing values in Crash_Year, Crash_Month, Crash_Day_of_Week, Severity, Speed_Zone; remove duplicates; standardise text fields (uppercase for Suburb, Local_Government_Area); create new features: is_weekend (boolean from day_of_week), is_peak_hour (boolean from time, 7-9am and 4-6pm), severity_level_encoded (ordinal: Fatal=4, Serious=3, Other=2, Non-injury=1). Export cleaned dataset as CSV. Expected output: cleaned_crashes_[date].csv with no missing values in key columns, new feature columns, and a data quality report showing: rows removed, columns with nulls before/after, data types._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-13.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Anomaly Detection Pipeline
  _Build a Python-to-SQL pipeline using Australian weather observations data: (1) Python: load weather CSV (temperature, rainfall, wind speed, location, date), clean missing values using forward-fill for time series data, calculate monthly aggregates (mean temp, total rainfall, max wind), save to staging CSV. (2) SQL: create a schema with tables for raw_weather and monthly_aggregates; load staging data; use window functions (LAG, LEAD) to calculate month-over-month temperature and rainfall anomalies compared to 10-year rolling average; identify months where anomaly > 2 standard deviations from mean using window functions; query final results showing: location, date, temperature_anomaly, rainfall_anomaly, is_anomaly (boolean). Expected deliverables: Python script with error handling, SQL schema creation and analytical queries, output CSV with anomaly flags for each location-month combination._
  📦 Dataset: `Australian Weather observations — Bureau of Meteorology / Kaggle (jsphyg)`
  📁 Submit as: `quest3_2026-12-13.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
