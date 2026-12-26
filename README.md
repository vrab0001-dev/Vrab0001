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
| 📅 Last Sync | 2026-12-26 14:39 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day rolling average price and momentum indicator for each stock. Create a CTE that ranks stocks by their price momentum (current price vs. 20-day average) within each trading date. Then identify the top 5 and bottom 5 momentum stocks for the most recent date in your dataset. Use window functions ROW_NUMBER() or RANK() to assign rankings. Expected output: A result set with columns: Date, Stock_Symbol, Current_Price, MA_20Day, Momentum_Percent, Momentum_Rank, sorted by momentum descending._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-26.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Risk Scoring Pipeline
  _Download NSW Road Crash Data (contains crash records with location, severity, vehicle count, weather conditions). Write a Python/pandas script to: (1) Clean missing values in severity and weather columns using mode/forward-fill strategies; (2) Standardise location names (strip whitespace, convert to title case); (3) Create a risk score feature as a weighted combination of severity (40%), vehicle count (30%), and weather hazard level (30%); (4) Flag high-risk crashes (risk_score > 75th percentile); (5) Export cleaned data to a CSV file. Document your cleaning decisions in comments. Expected output: A cleaned CSV with 15+ columns including the new risk_score and high_risk_flag columns._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-26.py`
- [ ] ⚡ **Python + SQL Quest:** Australian Wine Production ETL: Load, Transform, Query
  _Build a mini ETL pipeline: (1) Download Australian wine production data (vintage, region, variety, production volume); (2) Use Python/pandas to clean the data, handle missing values, convert units to consistent format (e.g., litres), and create a derived column for production efficiency (volume per region); (3) Load the cleaned data into a SQLite database (create table schema); (4) Write SQL queries to: find the top 3 wine varieties by total production volume, calculate region-wise average production over time using a window function, and identify regions with year-over-year production growth. Expected output: SQLite .db file + a Python script with inline SQL queries + results showing top varieties, regional trends, and growth analysis._
  📦 Dataset: `Australian Wine Production Statistics — Wine Australia (wineaustralia.com data)`
  📁 Submit as: `quest3_2026-12-26.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
