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
| 📅 Last Sync | 2026-12-24 14:55 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day rolling average price and identify stocks where the current closing price is at least 5% above their 20-day moving average. Use ROW_NUMBER() to rank these momentum stocks by their percentage gain within each sector. Include columns: ticker, date, close_price, rolling_avg_20day, pct_above_avg, rank_in_sector. Filter for the last trading day in your dataset only._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-24.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Risk Score Pipeline
  _Load NSW Road Crash Data (CSV format) and perform the following: (1) Handle missing values in injury_type and crash_type columns by forward-filling within each local government area; (2) Standardise datetime columns to ISO format; (3) Create a new 'crash_severity_score' column (0-100) based on number of fatalities, serious injuries, and other injuries weighted 50%, 30%, 20% respectively; (4) Remove duplicate crash records based on crash_id and date; (5) Export cleaned data to a new CSV with only crashes where severity_score > 40, sorted by date descending. Print summary statistics: total crashes cleaned, % of records removed, top 5 LGAs by average severity._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-24.py`
- [ ] ⚡ **Python + SQL Quest:** Australian Wine Production ETL & Trend Analysis
  _Build a mini ETL pipeline: (1) Download or load ABARES Australian wine production data (CSV); (2) Use Python/pandas to clean the data: convert volume and value columns to numeric, standardise vintage year format, handle missing regions by assigning 'Unknown'; (3) Load cleaned data into a SQLite database in a table called wine_production (columns: vintage_year, region, varietal, volume_litres, value_aud); (4) Write SQL queries to answer: What is the year-on-year growth rate (%) for total wine volume produced in the top 3 regions? Use a CTE to calculate previous year's volume, then join to current year. Output: region, vintage_year, volume, previous_year_volume, yoy_growth_pct. (5) Identify any data quality issues found during cleaning and document in a brief text summary._
  📦 Dataset: `Australian Wine Production Statistics — wineaustralia.com or ABARES agriculture.gov.au`
  📁 Submit as: `quest3_2026-12-24.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
