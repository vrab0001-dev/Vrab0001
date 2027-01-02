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
| 📅 Last Sync | 2027-01-02 14:54 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Stock Performance Rankings with Window Functions
  _Using the ASX 200 historical prices dataset, write a SQL query with window functions to: (1) Calculate the 30-day moving average for the top 5 most traded stocks by volume; (2) Rank stocks by percentage gain over the last quarter using RANK() and PARTITION BY sector; (3) Use LAG() to identify consecutive days where a stock closed lower than the previous day, and COUNT() the streak length. Return columns: stock_code, date, close_price, moving_avg_30d, rank_by_sector, consecutive_down_days. Filter for Q4 2026 data only._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2027-01-02.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning and Feature Engineering
  _Download the NSW Road Crash Data (includes crash details, casualties, vehicles). Write a Python/pandas script to: (1) Handle missing values in crash_severity and location columns (document your strategy—deletion, imputation, or flagging); (2) Create new features: crash_hour_of_day (extract from time), is_night_crash (22:00-05:00), speed_zone_category (bin speed limits into zones); (3) Validate that all dates are between 2015-2026 and remove outliers; (4) Export a cleaned CSV with summary statistics (crashes by hour, severity distribution, top 10 postcodes by crash count). Document your data quality checks in comments._
  📦 Dataset: `NSW Road Crash Data — NSW Department of Planning, data.nsw.gov.au`
  📁 Submit as: `quest2_2027-01-02.py`
- [ ] ⚡ **Combined Quest:** Australian Wine Production Analysis: SQL Aggregation + Python Pipeline
  _Combine Python and SQL to analyse Australian wine production trends: (1) In Python: Download or load the Australian Wine Production Statistics dataset. Clean the data—standardise region names (remove inconsistent spelling), handle missing vintage years, validate production volumes are positive numbers. Export to a staging CSV; (2) In SQL: Load the cleaned CSV into a database table. Write a query using CTEs to: calculate total production by wine type and region, rank regions by production volume using ROW_NUMBER(), compute year-over-year percentage change in production using LAG(), and identify the top 3 wine types with highest growth in the last 5 years; (3) Export SQL results back to Python and create a summary report (text file) listing: top regions, growing wine types, and any data quality issues found. Expected output: cleaned_wine_data.csv, SQL query results, summary_report.txt._
  📦 Dataset: `Australian Wine Production Statistics — Wine Australia (wineaustralia.com)`
  📁 Submit as: `quest3_2027-01-02.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
