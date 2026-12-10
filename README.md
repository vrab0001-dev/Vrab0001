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
| 📅 Last Sync | 2026-12-10 22:51 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day rolling average price and identify stocks where the current price exceeds the rolling average by more than 5%. Use window functions (AVG() OVER) to compute rolling averages partitioned by stock ticker, ordered by date. Then use LAG() to compare current price against the 20-day average. Return ticker, date, closing_price, rolling_avg_20d, and price_vs_avg_pct for all records where the spread exceeds 5%. Order results by ticker and date._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-10.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Severity Classification
  _Download NSW Road Crash Data and perform the following: (1) Load the CSV and inspect for missing values in crash_type, severity, and speed_zone columns; (2) Remove rows where severity is null or unknown; (3) Create a new column 'injury_risk_level' using a mapping: severity='Fatal' → 'Critical', severity='Serious injury' → 'High', severity='Non-injury' → 'Low'; (4) Fill missing speed_zone values with 'Unknown'; (5) Export the cleaned dataset to a new CSV file. Provide a summary report showing row counts before/after cleaning and value distribution for injury_risk_level._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-10.py`
- [ ] ⚡ **Combined Quest:** Australian Wine Production ETL Pipeline
  _Build a Python script that: (1) Fetches or loads Australian wine production data by region and vintage year (from Wine Australia or Kaggle); (2) Uses pandas to clean the data (handle missing values, standardise region names, convert volume to numeric); (3) Exports cleaned data to a CSV; (4) Creates a SQLite database and loads the cleaned data into a 'wine_production' table; (5) Runs a SQL query to rank regions by total production volume across all years, calculate year-over-year growth percentage using LAG(), and identify the top 5 regions by average production. Output the SQL results to a CSV report. Expected deliverables: cleaned CSV, SQLite database, and final ranking report._
  📦 Dataset: `Australian Wine Production Statistics — Wine Australia`
  📁 Submit as: `quest3_2026-12-10.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
