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
| 📅 Last Sync | 2026-12-12 23:45 AEDT |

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
  _Using ASX 200 historical price data, calculate a 20-day moving average and identify momentum shifts. Create a CTE to rank each stock by daily percentage change, then use LAG() to compare today's closing price against the previous day. Output: For the top 10 stocks by volume, show Date, Stock Symbol, Close Price, 20-day Moving Average, Daily % Change, and a column flagging whether momentum increased or decreased from the previous day. Order by Date descending and Stock Symbol ascending._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-12.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Risk Scoring
  _Download NSW Road Crash Data (provided as CSV from data.nsw.gov.au). Clean the dataset by: (1) Removing rows with missing Severity or Location coordinates, (2) Standardizing date formats to YYYY-MM-DD, (3) Handling categorical inconsistencies in Crash Type (e.g., 'Pedestrian Accident' vs 'Pedestrian'), (4) Creating a Risk Score column (0-100) based on number of vehicles involved and severity level. Output: A cleaned CSV with 5 additional columns (standardized_date, clean_crash_type, vehicles_count_verified, severity_code, risk_score) and a summary report showing % of rows removed, top 5 crash types by frequency, and average risk score by Local Government Area._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-12.py`
- [ ] ⚡ **Combined Quest:** Australian Weather Anomaly Detection Pipeline
  _Build an end-to-end pipeline: (1) Use Python/pandas to load Australian Weather observations data (Bureau of Meteorology dataset from Kaggle), clean temperature and rainfall columns, and calculate monthly statistics by location (mean temp, total rainfall, record highs/lows). (2) Export cleaned monthly aggregates to a SQL database or intermediate CSV. (3) Write SQL queries to: identify locations with temperature anomalies (>2 standard deviations from 10-year mean using window functions), rank months by rainfall deviation, and generate a report of the top 5 anomalous weather events by location and date. Expected output: A Python script that orchestrates the cleaning, a CSV of monthly aggregates, and a SQL script that produces a final anomaly report with Location, Month, Anomaly Type, Deviation Magnitude, and Rank._
  📦 Dataset: `Australian Weather Observations — Bureau of Meteorology (Kaggle: jsphyg Australian Weather)`
  📁 Submit as: `quest3_2026-12-12.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
