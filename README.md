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
| 📅 Last Sync | 2026-12-11 23:35 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day rolling average price for each stock ticker using window functions. Then, using a CTE, identify stocks where the current closing price is at least 5% above their 20-day rolling average (momentum signal). Rank these momentum stocks by their price-to-rolling-average ratio in descending order. Return: ticker, current_close, rolling_avg_20d, momentum_ratio, momentum_rank. Filter for the last trading date in your dataset._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-11.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Severity Categorisation
  _Load NSW Road Crash Data (CSV) and perform the following: (1) Handle missing values in injury_type and severity columns by imputing with 'Unknown'. (2) Create a new column crash_severity_category by mapping crash_severity_score (0–100) into brackets: 'Minor' (0–20), 'Moderate' (21–50), 'Severe' (51–80), 'Fatal' (81–100). (3) Remove duplicate crash records (keep first occurrence). (4) Filter for crashes in Sydney LGA only. (5) Save the cleaned dataset to a new CSV file. Output the shape of the final dataset and display the value counts for the new severity_category column._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-11.py`
- [ ] ⚡ **Python + SQL Quest:** Australian Weather Trends ETL Pipeline
  _Build a mini ETL pipeline: (1) Download or load Australian Weather Observations data (Bureau of Meteorology / Kaggle). (2) Use Python/pandas to clean the data: convert temperature columns to float, handle missing values in rainfall_mm and wind_speed_kmh, standardise date formats to YYYY-MM-DD. (3) Create a SQLite database and load the cleaned data into a weather_observations table. (4) Write a SQL query to calculate monthly average temperature and total rainfall for each city. Use a window function to rank cities by average temperature for each month (coldest to hottest). (5) Export the query result to a CSV file. Show the top 5 rows of the output._
  📦 Dataset: `Australian Weather Observations — Bureau of Meteorology (via Kaggle as jsphyg Australian Weather)`
  📁 Submit as: `quest3_2026-12-11.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
