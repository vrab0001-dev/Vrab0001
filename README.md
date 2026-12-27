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
| 📅 Last Sync | 2026-12-27 14:10 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Volatility Ranking with Window Functions
  _Using ASX 200 historical price data, calculate the 30-day rolling volatility (standard deviation of daily returns) for each stock. Use window functions to rank stocks by volatility within each month, identifying the top 5 most volatile stocks per month. Include a CTE to calculate daily percentage returns first, then apply ROW_NUMBER() to rank volatility tiers. Expected output: stock_code, trading_date, monthly_rank, volatility_30day, ordered by date and rank._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-27.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Aggregation Pipeline
  _Download NSW Road Crash Data and build a Python script using pandas to: (1) load the CSV, (2) handle missing values in Severity and Crash_Type columns using mode imputation, (3) standardise Street names (strip whitespace, convert to title case), (4) create a new column Crash_Hour from Crash_Time, (5) filter crashes with Injury_Count > 0, (6) group by LGA and Crash_Hour to find peak crash hours per local government area, (7) export results to crash_summary.csv. Expected output: LGA, Crash_Hour, Injury_Count_Total, Crash_Count._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-27.py`
- [ ] ⚡ **Combined Quest:** Australian Wine Production Analysis: Python ETL + SQL Analytics
  _Build an end-to-end pipeline: (1) Use Python/pandas to scrape or load Australian wine production statistics (by region and vintage year). Clean the data: handle null values, standardise region names, convert production volumes to consistent units (tonnes). Save to PostgreSQL/SQLite table wine_production with columns (region, vintage_year, varietal, production_tonnes, value_aud). (2) Write SQL queries using window functions to: calculate year-over-year growth by region (LAG function), rank regions by production volume within each vintage (RANK), create a CTE to identify top 3 growth regions. Expected output: SQL result set showing region, vintage_year, production_tonnes, yoy_growth_percent, regional_rank._
  📦 Dataset: `Australian Wine Production Statistics — wineaustralia.com or Kaggle`
  📁 Submit as: `quest3_2026-12-27.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
