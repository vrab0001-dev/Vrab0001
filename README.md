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
| 📅 Last Sync | 2026-11-30 15:51 AEDT |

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
  _Using ASX 200 historical price data, calculate a 30-day rolling standard deviation of daily returns for each stock using window functions. Rank stocks by volatility within each month using ROW_NUMBER() and RANK(). Identify the top 5 most volatile stocks in the latest month and show their volatility score, rank, and previous month's volatility using LAG(). Expected output: A result set with stock symbol, volatility_rank, current_volatility, previous_month_volatility, and rank_change columns._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-11-30.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Aggregation Pipeline
  _Download NSW Road Crash Data and perform the following cleaning pipeline: (1) Handle missing values in injury_type and crash_type columns by researching typical imputation strategies; (2) Standardise location names (strip whitespace, convert to title case); (3) Create a new column for crash severity based on injury count thresholds; (4) Remove duplicate records based on crash_id and timestamp; (5) Export cleaned data to a new CSV. Write a Python script using pandas that logs each step (rows removed, transformations applied) and validates data quality before export._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-11-30.py`
- [ ] ⚡ **Combined Quest:** Australian Wine Production Trend Analysis & ETL Automation
  _Build an ETL pipeline combining Python and SQL: (1) Use Python with pandas to fetch and clean Australian wine production data (handle missing vintage years, standardise region names, convert volume units to consistent format); (2) Load cleaned data into a local SQLite database; (3) Write SQL queries using CTEs to calculate year-over-year production growth by region, moving averages of production volume, and identify regions with declining production trends over the last 10 years; (4) Create a summary report showing top 5 growth regions and top 5 declining regions with their trend analysis. Expected deliverables: cleaned CSV, SQLite schema, SQL query file, and a summary results file._
  📦 Dataset: `Australian Wine Production Statistics — wineaustralia.com`
  📁 Submit as: `quest3_2026-11-30.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
