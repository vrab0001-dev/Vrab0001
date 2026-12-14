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
| 📅 Last Sync | 2026-12-14 22:18 AEDT |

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
- [ ] 🗄️ **SQL Quest:** ASX 200 Momentum Rankings with Window Functions
  _Using ASX 200 historical price data, calculate the 30-day price momentum for each stock. Use window functions (ROW_NUMBER, LAG) to rank stocks by momentum within each sector. Write a CTE that identifies the top 5 momentum gainers and top 5 momentum losers for the most recent trading date. Output should include: stock_code, sector, current_price, price_30_days_ago, momentum_pct, momentum_rank_in_sector, and trading_date._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-14.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Risk Score Pipeline
  _Download NSW Road Crash Data and build a data cleaning pipeline in pandas that: (1) handles missing values in severity, crash_type, and location columns; (2) standardises inconsistent suburb/council names using fuzzy matching; (3) creates a risk_score column based on severity, crash_type frequency, and time_of_day; (4) exports cleaned data to CSV with metadata (rows processed, nulls handled, transformations applied). Write the script with logging to track each cleaning step._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-14.py`
- [ ] ⚡ **Combined Quest:** Great Barrier Reef Coral Bleaching Trend Analysis
  _Combine Python and SQL to analyse reef health data: (1) In Python: load Great Barrier Reef monitoring data from AIMS, clean bleaching severity scores, aggregate by reef_zone and year; (2) Export to SQLite database; (3) In SQL: use window functions to calculate year-over-year change in bleaching severity, identify zones with accelerating bleaching trends, and rank zones by deterioration rate; (4) Return final dataset with: reef_zone, year, bleaching_severity, yoy_change_pct, deterioration_rank, and 3yr_trend_direction (improving/stable/declining). Create a summary report showing which reef zones are of highest concern._
  📦 Dataset: `Great Barrier Reef Monitoring Data — aims.gov.au`
  📁 Submit as: `quest3_2026-12-14.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
