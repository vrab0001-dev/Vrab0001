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
| 📅 Last Sync | 2026-12-25 14:41 AEDT |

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
  _Using ASX 200 historical price data, calculate the 30-day rolling standard deviation of daily returns for each stock using window functions. Rank stocks by volatility within each month using RANK() OVER(), and identify the top 5 most volatile stocks in the latest month. Use a CTE to first calculate daily returns (percentage change), then apply window functions to compute rolling volatility. Expected output: stock_code, trading_date, daily_return, rolling_volatility, volatility_rank, month_year._
  📦 Dataset: `ASX 200 historical prices — Kaggle`
  📁 Submit as: `quest1_2026-12-25.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Aggregation Pipeline
  _Download NSW Road Crash Data and build a Python pandas script to: (1) clean the dataset by handling missing values in crash severity, location coordinates, and vehicle type columns; (2) standardise datetime formats and extract year, month, and day of week; (3) remove duplicate records based on crash ID; (4) filter for crashes in 2024 only; (5) aggregate crashes by local government area (LGA) and severity level; (6) export the cleaned and aggregated data to a new CSV file. Document any data quality issues found. Expected output: cleaned_crashes_2024_by_lga.csv with columns: lga, severity, crash_count, date_range._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-25.py`
- [ ] ⚡ **Combined Quest:** Great Barrier Reef Monitoring Dashboard: Data Pipeline
  _Build an end-to-end pipeline combining Python and SQL: (1) Use Python + pandas to download and clean Great Barrier Reef monitoring data (temperature, coral bleaching index, survey dates, reef location); (2) standardise location data (latitude/longitude) and handle missing bleaching measurements; (3) load the cleaned data into a SQLite database with appropriate schema (reef_id as primary key, survey_date, temperature, bleaching_index, location); (4) write SQL queries to: identify reefs with temperature increases > 1.5°C year-over-year (using LAG window function), rank reefs by bleaching severity within each quarter, and calculate a 12-month rolling average of bleaching index by reef zone. Expected deliverables: (a) Python script (data_pipeline.py) showing extraction, cleaning, loading; (b) SQL queries file (reef_analysis.sql) with the three analytical queries; (c) summary CSV: reef_id, zone, latest_temperature, bleaching_risk_level, trend._
  📦 Dataset: `Great Barrier Reef Monitoring Data — aims.gov.au`
  📁 Submit as: `quest3_2026-12-25.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
