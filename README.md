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
| 📅 Last Sync | 2026-12-29 16:07 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Volatility Analysis with Window Functions
  _Using ASX 200 historical prices dataset, calculate the 20-day rolling average price and volatility (standard deviation) for each stock using window functions. Then identify the top 10 stocks by volatility in the last quarter. Use a CTE to first calculate daily returns, then a second CTE to compute rolling statistics using ROW_NUMBER and PARTITION BY. Expected output: stock symbol, current price, 20-day rolling average, rolling volatility, and rank by volatility._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-29.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning and Aggregation
  _Download NSW Road Crash Data (contains crash records with location, severity, vehicle type, weather conditions). Clean the dataset by handling missing values in key columns (use forward fill for temporal data, mode for categorical). Remove duplicate records based on crash ID and timestamp. Then aggregate crashes by Local Government Area (LGA) and severity level, calculating count, injury rate, and average number of vehicles involved. Export cleaned data and aggregation results to separate CSV files with descriptive headers._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-29.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Data ETL Pipeline
  _Build a Python script that reads Bureau of Meteorology observations data (temperature, rainfall, wind speed) for 3 major Australian cities over the past 12 months. Use pandas to clean data (handle missing values, standardise date formats, remove outliers using IQR method). Create a SQLite database with a schema for weather observations including date, city, temperature, rainfall, wind_speed. Insert cleaned data using Python. Then run SQL queries to: (1) Find the hottest day per city, (2) Calculate monthly average rainfall per city using window functions, (3) Identify anomalies (days where temperature was 2+ standard deviations from monthly mean). Output summary statistics and anomaly report._
  📦 Dataset: `Australian Weather Observations — Bureau of Meteorology / Kaggle`
  📁 Submit as: `quest3_2026-12-29.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
