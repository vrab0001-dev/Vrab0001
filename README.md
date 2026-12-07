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
| 📅 Last Sync | 2026-12-07 15:56 AEDT |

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
  _Using ASX 200 historical price data, calculate the 30-day rolling standard deviation of daily returns for each stock using window functions. Rank stocks by volatility within each month using ROW_NUMBER(). Then use a CTE to identify the top 5 most volatile stocks for each month in 2024. Expected output: month, stock_code, volatility_rank, rolling_std_dev, ordered chronologically._
  📦 Dataset: `ASX 200 historical prices — Kaggle`
  📁 Submit as: `quest1_2026-12-07.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Automation
  _Download NSW Road Crash Data and build a Python script using pandas that: (1) loads the CSV, (2) handles missing values in injury_type and crash_type columns by forward-filling, (3) standardises date formats, (4) creates a new column for crash_hour extracted from time_of_day, (5) removes duplicate records based on crash_id, (6) exports a cleaned CSV. Document any data quality issues found. Expected output: cleaned_crashes.csv with 5+ new derived columns and row count before/after cleaning._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-07.py`
- [ ] ⚡ **Combined Quest:** Great Barrier Reef Health Trend Analysis Pipeline
  _Build an end-to-end data pipeline: (1) Download Great Barrier Reef monitoring data (coral bleaching, water temperature, health scores), (2) use Python/pandas to clean, aggregate by reef zone and year, calculate year-on-year change in health metrics, (3) load cleaned data into a SQLite database, (4) write SQL queries using CTEs and window functions to identify: which reef zones show declining health trends (using LAG to compare years), and rank zones by recovery rate. Expected output: SQLite database with cleaned_reef_data table, plus SQL file with 2 analytical queries showing trend analysis results._
  📦 Dataset: `Great Barrier Reef monitoring data — aims.gov.au`
  📁 Submit as: `quest3_2026-12-07.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
