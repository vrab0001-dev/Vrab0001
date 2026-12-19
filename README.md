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
| 📅 Last Sync | 2026-12-19 13:54 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Momentum Ranking with Window Functions
  _Using ASX 200 historical price data, calculate the 30-day price momentum for each stock. Use window functions (LAG, ROW_NUMBER) to rank stocks by momentum within each trading day. Create a CTE to isolate the top 10 momentum gainers for each day in the last quarter. Expected output: a table showing date, stock symbol, closing price, 30-day price change percentage, and daily rank (1-10) ordered by rank._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-19.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Risk Score Automation
  _Download NSW Road Crash Data (contains crash records with location, time, severity, vehicle type). Write a Python script using pandas to: (1) clean missing values in crash severity and location columns; (2) standardise date/time formats; (3) create a risk score (1-10) based on number of vehicles, speed zone, and time of day; (4) export cleaned data with risk scores to a new CSV. Expected output: a cleaned CSV file with 5+ additional engineered columns, no nulls in critical fields, and a risk_score column._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-19.py`
- [ ] ⚡ **Combined Quest:** Great Barrier Reef Monitoring Pipeline: SQL + Python Automation
  _Build a mini data pipeline: (1) Download Great Barrier Reef monitoring data (coral health, bleaching events, water temperature). (2) Use Python + pandas to load, clean, and validate the data (remove duplicates, handle missing temperature readings, standardise location names). (3) Create a SQLite database and load the cleaned data into two tables: reef_observations and bleaching_events. (4) Write SQL queries to: identify reefs with declining health scores over the last 12 months (use window functions); calculate average water temperature by region and bleaching severity (use GROUP BY + HAVING); rank regions by risk. (5) Export results to CSV. Expected output: a SQLite database, cleaned CSV input, and three result CSVs showing health trends, temperature analysis, and risk rankings._
  📦 Dataset: `Great Barrier Reef Monitoring Data — aims.gov.au`
  📁 Submit as: `quest3_2026-12-19.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
