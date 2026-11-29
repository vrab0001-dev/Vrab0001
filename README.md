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
| 📅 Last Sync | 2026-11-29 15:19 AEDT |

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
  _Using ASX 200 historical price data, calculate the 30-day rolling standard deviation of daily returns for each stock using window functions. Rank stocks by volatility within each month using ROW_NUMBER() and RANK(). Create a CTE to calculate daily returns (percentage change), then use another CTE to compute rolling volatility. Finally, identify the top 5 most volatile stocks each month and show their rank, stock symbol, volatility score, and the date range. Output should be ordered by month descending, then volatility descending._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-11-29.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning and Aggregation Pipeline
  _Download NSW Road Crash Data (contains collision details, injuries, locations). Write a Python/pandas script that: (1) loads the CSV, (2) handles missing values in injury/fatality columns by filling with 0, (3) standardises suburb names to title case, (4) removes duplicate crash records based on crash ID and timestamp, (5) creates a new column 'severity_category' (fatal/serious injury/other injury/non-injury based on injury counts), (6) exports the cleaned dataset to a new CSV. Document your data quality checks and row counts before/after cleaning. Expected output: cleaned CSV file with 5+ new derived columns and a summary report of changes made._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-11-29.py`
- [ ] ⚡ **Combined Quest:** Australian Wine Production Analysis: SQL Extraction + Python Transformation
  _Complete a two-stage data engineering task: STAGE 1 (SQL): Query an Australian wine production database (or wine statistics dataset) to extract: total production volume by region and varietal, production trend over the last 5 years, and regions with >10% year-on-year growth. Export results to CSV. STAGE 2 (Python): Load the SQL output CSV, clean any formatting inconsistencies, calculate market share % by region, create a pivot table showing production by varietal across top 5 regions, identify emerging varietals (>50% growth in last 2 years), and generate a final summary CSV with top performers. Create a simple text report explaining which regions are growing fastest and why this matters for Australian wine exports._
  📦 Dataset: `Australian Wine Production Statistics — wineaustralia.com or ABARES agriculture data`
  📁 Submit as: `quest3_2026-11-29.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
