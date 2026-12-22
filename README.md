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
| 📅 Last Sync | 2026-12-22 15:40 AEDT |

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
  _Using ASX 200 historical price data, calculate the 30-day rolling standard deviation of daily returns for each stock using window functions. Rank stocks by volatility within each month using ROW_NUMBER(). Identify the top 5 most volatile stocks for each month in 2025. Expected output: month, stock_code, volatility_rank, rolling_std_dev, ordered by month and rank. Use a CTE to calculate daily returns (percentage change), then a second CTE for rolling statistics._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-22.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Feature Engineering
  _Download NSW Road Crash Data (contains crash records with temporal, geographic, and severity columns). Clean the dataset by: (1) handling missing values in Crash_Type and Severity columns using mode imputation, (2) converting Crash_Date to datetime and extracting hour_of_day and day_of_week features, (3) standardising Location postcodes to uppercase and removing duplicates, (4) filtering for crashes in Greater Sydney only. Export cleaned dataset to CSV. Expected output: a cleaned CSV with 15+ columns including temporal features, with at least 80% data completeness._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-22.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Patterns: SQL + Python Pipeline
  _Build a data pipeline: (1) Using Python/pandas, download Australian Bureau of Meteorology weather observations (temperature, rainfall, wind speed) for a major city like Sydney for the past 2 years. Clean missing values and standardise column names (snake_case). Save to a local SQLite database. (2) In SQL, create a query using window functions (LAG, LEAD) to calculate 7-day moving average temperature and identify anomalies (days where temp differs by >3°C from previous day). Use a CTE to rank the top 10 anomalous days by magnitude. (3) Return results sorted by date with columns: date, temp, 7day_moving_avg, temp_change, anomaly_rank. Expected output: a CSV report of identified weather anomalies._
  📦 Dataset: `Australian Weather Observations — Bureau of Meteorology (Kaggle jsphyg dataset)`
  📁 Submit as: `quest3_2026-12-22.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
