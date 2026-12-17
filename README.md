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
| 📅 Last Sync | 2026-12-17 14:44 AEDT |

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
  _Using ASX 200 historical price data, calculate a 7-day rolling average price and identify momentum shifts. For each stock, use ROW_NUMBER() to rank days by price change, LAG() to compare current price to previous day, and a CTE to filter only stocks where the 7-day rolling average crossed above/below the 30-day rolling average in the last 30 days. Return stock symbol, date, current price, 7-day MA, 30-day MA, and momentum direction (bullish/bearish). Order by momentum strength._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-17.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Export Pipeline
  _Download NSW Road Crash Data (from Transport NSW open data portal). The dataset contains messy categorical columns (crash type, severity, lighting conditions) with inconsistent formatting, missing values, and typos. Write a Python script using pandas that: (1) loads the CSV, (2) standardises all categorical columns to title case and removes leading/trailing whitespace, (3) fills missing severity values with 'Unknown', (4) removes duplicate crash records based on crash ID and date, (5) exports a cleaned CSV. Document the number of rows removed and columns standardised._
  📦 Dataset: `NSW Road Crash Data — Transport NSW open data portal`
  📁 Submit as: `quest2_2026-12-17.py`
- [ ] ⚡ **Combined Quest:** Australian Wine Production Trend Report Pipeline
  _Build an end-to-end data pipeline: (1) Download Australian wine production data by region and varietal from Wine Australia. (2) Use Python/pandas to clean the dataset—handle missing vintage years, standardise region names, and convert production volumes to consistent units (tonnes). (3) Load the cleaned data into a SQL database (SQLite or CSV-backed approach). (4) Write SQL queries to calculate: total production by region over last 5 years, year-on-year growth rate using LAG() window function, and top 3 varietals by growth trajectory. (5) Export results to a CSV summary report showing region, varietal, 5-year total, and growth %. Include both Python cleaning script and SQL queries in your submission._
  📦 Dataset: `Australian Wine Production Statistics — Wine Australia`
  📁 Submit as: `quest3_2026-12-17.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
