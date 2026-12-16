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
| 📅 Last Sync | 2026-12-16 21:27 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day rolling average price and identify stocks that have crossed above/below this moving average in the last 5 trading days. Use window functions (ROW_NUMBER, LAG) to rank stocks by momentum score (current price vs 20-day MA). Return top 10 stocks with highest positive momentum, including: stock_code, current_price, moving_average_20d, momentum_score, days_since_crossover. Use a CTE to calculate the moving average first, then another CTE to identify crossovers._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-16.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Risk Score Calculation
  _Download NSW Road Crash Data and perform the following: (1) Clean the dataset by handling missing values in Severity, Speed_Limit, and Weather columns using appropriate imputation strategies; (2) Remove duplicate records based on crash_id; (3) Create a risk_score column calculated as: (casualty_count * severity_weight + speed_limit_factor + weather_risk_factor) / 100, where severity is weighted 1-5, speed categorised into risk bands, and weather conditions mapped to risk multipliers; (4) Identify and flag high-risk crash locations (risk_score > 75th percentile); (5) Export cleaned data to CSV with derived columns. Use pandas, numpy, and document your imputation choices._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-16.py`
- [ ] ⚡ **Combined Quest:** Great Barrier Reef Monitoring Pipeline: SQL Analysis + Python ETL
  _Build a mini data pipeline: (1) Python task: Extract Great Barrier Reef monitoring data (coral bleaching, temperature, year), clean it (handle missing observations, validate date ranges, standardise location names), transform into a staging CSV with columns: reef_region, survey_date, water_temperature, bleaching_severity (0-100), observation_count. (2) SQL task: Load staged data into a SQL table, then write a query using window functions to calculate: year-over-year temperature change per region (using LAG), rank regions by worsening bleaching trend (using RANK), identify anomalous temperature spikes (observations > 2 standard deviations from regional mean using window function). Output: region, year, temp_change_yoy, bleaching_rank, is_temperature_anomaly, anomaly_magnitude. Use a CTE for statistical calculations._
  📦 Dataset: `Great Barrier Reef Monitoring Data — aims.gov.au`
  📁 Submit as: `quest3_2026-12-16.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
