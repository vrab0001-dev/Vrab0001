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
| 📅 Last Sync | 2026-12-30 14:57 AEDT |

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
  _Using ASX 200 historical prices dataset, calculate the 30-day rolling standard deviation of daily returns for each stock using window functions. Rank stocks by volatility within each month using ROW_NUMBER() and RANK(). Identify the top 5 most volatile stocks in the latest month. Write a CTE-based query that: (1) calculates daily percentage change, (2) computes rolling std dev partitioned by stock symbol ordered by date, (3) ranks stocks within each month by volatility. Output: stock_symbol, month, volatility_rank, rolling_std_dev, ranked_position. Expected output: 5 rows showing high-volatility stocks with their rankings._
  📦 Dataset: `ASX 200 Historical Stock Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-30.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning and Feature Engineering
  _Download NSW Road Crash Data (contains crash records, vehicle types, casualty counts, severity levels). Using pandas: (1) handle missing values in crash_severity and vehicle_type columns (drop rows where severity is null, fill vehicle_type with 'Unknown'), (2) standardise datetime columns to ISO format, (3) create new features: crash_hour (extracted from time), is_fatal (1 if severity='Fatal' else 0), day_of_week from date, (4) remove duplicates based on crash_id, (5) filter for crashes in 2024 only, (6) export cleaned dataset to CSV with proper encoding. Validation: print shape before/after cleaning, value_counts of is_fatal, and sample of 5 rows. Expected output: cleaned CSV file with 8+ columns and 90%+ of original rows retained._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-30.py`
- [ ] ⚡ **Combined Quest:** Great Barrier Reef Health Monitoring ETL Pipeline
  _Build an end-to-end data pipeline: (1) Python task: download/load Great Barrier Reef monitoring data (coral cover %, water temperature, bleaching events by reef site and date), clean missing values using forward-fill for time-series, standardise site_name values (trim whitespace, lowercase), create aggregated monthly summary (mean temp, max bleaching %, coral cover trend), export to CSV. (2) SQL task: load cleaned data into SQLite/PostgreSQL, create a schema with tables: reef_sites (site_id, site_name, region), monitoring_events (event_id, site_id, date, water_temp, bleaching_percent, coral_cover). (3) Write SQL query using window functions to: calculate month-over-month change in bleaching percentage per site using LAG(), identify sites with deteriorating coral health (bleaching increase >5% month-on-month), rank sites by severity using RANK() PARTITION BY region. Output: CSV report with site_name, region, current_bleaching_%, mom_change, severity_rank. Expected: 15-30 reef sites with health trends visualised in final report._
  📦 Dataset: `Great Barrier Reef Monitoring Data — aims.gov.au`
  📁 Submit as: `quest3_2026-12-30.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
