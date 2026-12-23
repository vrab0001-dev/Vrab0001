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
| 📅 Last Sync | 2026-12-23 14:52 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Momentum Tracking with Window Functions
  _Using ASX 200 historical prices dataset, write a CTE-based query that calculates a 20-day moving average price for each stock ticker, then ranks stocks by their current price relative to this moving average (highest deviation first). Include columns: ticker, date, closing_price, moving_avg_20day, price_deviation_pct, and rank_by_deviation. Filter for the last 90 days of data and only include stocks with at least 20 trading days in the window._
  📦 Dataset: `ASX 200 historical prices — Kaggle`
  📁 Submit as: `quest1_2026-12-23.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning and Aggregation Pipeline
  _Download NSW Road Crash Data (contains collision records with datetime, location, severity, vehicle type, etc.). Write a Python pandas script that: (1) loads the CSV, (2) standardises datetime formats and handles missing postcodes, (3) removes duplicate records based on crash ID and timestamp, (4) creates a new column categorising crashes by time-of-day (early morning 0-6, morning 6-12, afternoon 12-18, night 18-24), (5) exports a cleaned CSV with crash counts aggregated by LGA (Local Government Area), time-of-day category, and severity level. Expected output: a summary CSV with columns: LGA, time_of_day, severity, crash_count._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-23.py`
- [ ] ⚡ **Combined Quest:** Australian Wine Production Analytics Pipeline
  _Build an end-to-end data engineering task: (1) Use Python pandas to fetch and clean ABARES wine production data (vintage year, region, varietal, production volume in tonnes). Handle missing regions and standardise varietal names to title case. (2) Load the cleaned data into a SQLite database with appropriate schema (tables: regions, varietals, production_records). (3) Write a SQL query using window functions to calculate year-over-year production growth % for each region-varietal combination, rank top 5 growth performers per region, and identify any production contractions (negative growth). Export final results to CSV showing: region, varietal, year, production_volume, yoy_growth_pct, rank_in_region. Test your pipeline with at least 3 years of data._
  📦 Dataset: `ABARES wine production statistics — agriculture.gov.au`
  📁 Submit as: `quest3_2026-12-23.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
