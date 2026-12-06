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
| 📅 Last Sync | 2026-12-06 15:38 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day rolling average price and identify stocks that have crossed above their moving average in the last 5 trading days. Use window functions (AVG() OVER, ROW_NUMBER() OVER) and CTEs to: (1) Calculate the 20-day moving average for each stock, (2) Identify the most recent price relative to MA, (3) Flag stocks where price crossed above MA within last 5 days, (4) Rank these stocks by momentum (price % above MA). Return top 10 stocks with their current price, 20-day MA, and momentum rank._
  📦 Dataset: `ASX 200 historical prices — Kaggle`
  📁 Submit as: `quest1_2026-12-06.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Aggregation Pipeline
  _Download NSW Road Crash Data and build a data cleaning script using pandas that: (1) Loads the CSV, identifies missing values and data type mismatches, (2) Cleans location data by standardising LGA names and removing invalid coordinates, (3) Converts datetime fields correctly and extracts year/month/day_of_week, (4) Removes duplicate records based on crash ID and timestamp, (5) Aggregates crashes by LGA and severity level, (6) Outputs a cleaned CSV and a summary report showing crash counts by LGA, top 5 dangerous suburbs, and trend by day-of-week. Use data validation assertions to ensure data quality._
  📦 Dataset: `NSW Road Crash Data — NSW Government (data.nsw.gov.au)`
  📁 Submit as: `quest2_2026-12-06.py`
- [ ] ⚡ **Combined Quest:** Australian Wine Production End-to-End Analysis
  _Build an end-to-end pipeline combining Python and SQL: (1) Use pandas to fetch or load Australian wine production statistics by region/vintage, clean the data (handle missing regions, convert volume units to consistent format, validate vintage years), and load into a local SQLite database as a 'wine_production' table, (2) Write SQL queries to calculate: cumulative production by region over time using window functions (SUM() OVER PARTITION BY region ORDER BY vintage), year-over-year growth rates using LAG(), and identify the top 3 growth regions in the last 5 years, (3) Export results to CSV and create a summary report showing regional trends, production volatility (coefficient of variation), and forecast if certain regions are growing/declining. Expected output: cleaned data in SQLite, SQL query results CSV, and summary insights document._
  📦 Dataset: `Australian wine production statistics — Wine Australia or ABS`
  📁 Submit as: `quest3_2026-12-06.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
