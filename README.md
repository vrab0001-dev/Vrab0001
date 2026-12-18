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
| 📅 Last Sync | 2026-12-18 13:58 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Volatility Rankings with Rolling Windows
  _Using ASX 200 historical price data, calculate the 30-day rolling standard deviation of daily returns for each stock. Rank stocks by their volatility within each month using ROW_NUMBER(). Identify the top 5 most volatile stocks in the latest month and show their volatility score, previous month's rank, and the change in rank. Use a CTE to calculate returns, another CTE for rolling volatility, and a final query with window functions to compare month-over-month rankings._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-18.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Aggregation
  _Download NSW Road Crash Data (contains crash location, severity, vehicle type, weather conditions, etc.). Write a Python script using pandas to: (1) handle missing values in crash severity and weather columns (document your strategy), (2) standardise location names (remove extra whitespace, convert to title case), (3) filter crashes with severity >= 'Serious Injury', (4) create a new column for crash hour extracted from timestamp, (5) aggregate crashes by local government area (LGA) and hour of day, counting total crashes and calculating average number of vehicles involved. Export the cleaned dataset and aggregated summary to separate CSV files._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-18.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Patterns: Python ETL + SQL Analytics
  _Part 1 (Python): Download Australian Weather observations data from Bureau of Meteorology (Kaggle). Clean the dataset: handle missing temperatures/rainfall values, standardise station names, convert date strings to datetime, remove duplicate records. Create a new feature: 'temperature_anomaly' (actual temp minus 30-year station average). Export to CSV. Part 2 (SQL): Load the cleaned CSV into a database. Write a query using window functions (LAG, LEAD) to identify temperature anomalies: find consecutive days where temperature was 5°C+ above the 30-year average for each station. Use a CTE to rank these anomaly periods, then return the top 10 longest consecutive anomaly periods by station, showing start date, end date, duration, and peak temperature. This simulates real climate analysis workflows._
  📦 Dataset: `Australian Weather observations — Bureau of Meteorology / Kaggle`
  📁 Submit as: `quest3_2026-12-18.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
