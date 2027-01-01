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
| 📅 Last Sync | 2027-01-01 15:23 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Stock Performance Rankings with Moving Averages
  _Using ASX 200 historical price data, write a SQL query with window functions to: (1) Calculate a 20-day moving average of closing prices for each stock using AVG() OVER(), (2) Rank stocks by their current price relative to their 20-day moving average (premium/discount %), (3) Use ROW_NUMBER() to identify the top 5 gainers and bottom 5 losers in the last 30 days, (4) Return columns: stock_code, current_price, moving_avg_20d, price_vs_ma_pct, rank_gainers, rank_losers. Filter for ASX 200 constituent stocks only._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2027-01-01.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Risk Score Pipeline
  _Download NSW Road Crash Data (contains crash location, severity, vehicle count, weather conditions, time). Write a Python/pandas script to: (1) Handle missing values in crash_severity and weather_condition columns (impute or drop as appropriate), (2) Standardise location data by removing duplicates caused by spelling variations, (3) Create a risk_score feature (0-100) based on crash_severity weight, number_of_vehicles, and time_of_day (night crashes weighted higher), (4) Filter crashes from last 12 months only, (5) Export cleaned dataset with risk_score to a new CSV file. Document your data quality checks._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2027-01-01.py`
- [ ] ⚡ **Combined Quest:** ABS Census Demographic Analysis: Population Density & Urban Growth Trends
  _Combine Python and SQL in a data pipeline: (1) Using Python/pandas, load ABS Census 2021 data (suburb-level population, area, demographics) and clean it—handle postcodes with missing area data, standardise suburb names, calculate population_density = population / area_km2, (2) Export cleaned data to a CSV, (3) Create a SQL schema and load the CSV into a local database (SQLite or PostgreSQL), (4) Write a SQL query with CTEs to identify: suburbs with >500 people/km2 density, year-on-year growth rate using LAG() window function (comparing 2016 vs 2021 census), top 10 fastest-growing suburbs by absolute population increase, (5) Output a results table with suburb_name, density_2021, growth_rate_pct, population_2021, population_2016. Provide both the Python script and SQL query._
  📦 Dataset: `ABS Census 2021 — abs.gov.au`
  📁 Submit as: `quest3_2027-01-01.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
