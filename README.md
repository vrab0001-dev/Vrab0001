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
| 📅 Last Sync | 2026-12-09 19:18 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day moving average and identify momentum shifts. Create a CTE that ranks each stock by daily percentage change within its sector. Then use window functions (LAG, ROW_NUMBER) to find the top 5 stocks that crossed above their 20-day moving average in the last 30 days. Output: stock_code, sector, current_price, moving_avg_20d, days_since_crossover, rank_in_sector. Order by rank_in_sector ascending._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-09.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Risk Scoring
  _Download NSW Road Crash Data (contains crash details, locations, severity). Write a Python script using pandas to: (1) handle missing values in injury count and weather columns using forward fill and mode imputation; (2) standardise suburb names (title case, strip whitespace); (3) create a risk_score column (severity * frequency of crashes in that location over time); (4) filter crashes with risk_score > median; (5) export cleaned CSV with columns: crash_id, suburb, risk_score, severity, weather_condition, speed_zone. Expected output: CSV file with 500-2000 rows, no nulls in key columns._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-09.py`
- [ ] ⚡ **Combined Quest:** Great Barrier Reef Coral Bleaching Trend Report
  _Integrate Great Barrier Reef monitoring data (reef health, bleaching events, temperature anomalies) with Australian Bureau of Meteorology historical sea surface temperature data. (1) In Python/pandas: load both datasets, merge on date and location (reef zone), handle date formatting inconsistencies, calculate year-over-year temperature change. (2) In SQL: create a table from the cleaned data, then write a query using CTEs and window functions to identify bleaching events preceded by temperature spikes (>1.5°C above 20-year average). Output: event_id, reef_zone, bleaching_severity, temp_spike_days_prior, trend (increasing/stable/decreasing). Include a summary: total events detected, zones most at risk (ranked)._
  📦 Dataset: `Great Barrier Reef Monitoring Data — aims.gov.au; Australian Weather Observations — Bureau of Meteorology (Kaggle jsphyg dataset)`
  📁 Submit as: `quest3_2026-12-09.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
