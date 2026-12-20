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
| 📅 Last Sync | 2026-12-20 13:39 AEDT |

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
  _Using ASX 200 historical price data, calculate the 30-day rolling standard deviation of daily returns for each stock. Use window functions (ROW_NUMBER, LAG) to identify the top 10 most volatile stocks and their volatility ranking over the last trading month. Include stock symbol, current price, 30-day volatility score, and volatility rank. Order by volatility descending. Expected output: table with 10 rows showing volatile ASX stocks with their metrics._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-20.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Aggregation Pipeline
  _Download NSW Road Crash Data (contains crash location, severity, vehicle type, weather conditions). Write a Python script using pandas that: (1) loads the CSV, (2) handles missing values in severity and weather columns by forward-filling then dropping nulls, (3) standardises suburb names to title case, (4) creates a new column 'crash_hour' extracted from timestamp, (5) filters crashes with severity='Fatal' or 'Serious injury', (6) exports cleaned data to a new CSV. Expected output: cleaned CSV file with ~500-1000 rows, no nulls in key columns, ready for analysis._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-20.py`
- [ ] ⚡ **Combined Quest:** Weather Impact on Road Crashes: Python ETL + SQL Analytics
  _Combine NSW Road Crash Data with Australian Bureau of Meteorology weather observations. (1) Use Python/pandas to load crash data and weather CSV, merge on date and location (fuzzy matching on suburb), handle missing weather records. (2) Export merged dataset to a new CSV. (3) Write SQL queries on the merged data to: find the top 5 weather conditions with highest crash frequency, calculate average crash severity by weather type using GROUP BY and HAVING, rank weather conditions by crash count using RANK() window function. Expected output: (a) merged CSV file, (b) SQL query results showing 5 rows of weather-crash correlations with counts and severity averages._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au + Australian Weather Observations — Bureau of Meteorology / Kaggle`
  📁 Submit as: `quest3_2026-12-20.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
