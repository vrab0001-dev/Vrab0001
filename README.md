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
| 📅 Last Sync | 2026-12-28 14:42 AEDT |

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
  _Using ASX 200 historical price data, calculate the 30-day rolling standard deviation of daily returns for each stock. Use window functions (ROW_NUMBER, LAG) to rank stocks by volatility on the most recent date. Create a CTE to identify the top 10 most volatile stocks and bottom 10 least volatile stocks. Expected output: a table showing stock symbol, current price, 30-day volatility rank, volatility score, and volatility category (High/Medium/Low)._
  📦 Dataset: `ASX 200 Historical Prices — Kaggle`
  📁 Submit as: `quest1_2026-12-28.sql`
- [ ] 🐍 **Python Quest:** NSW Road Crash Data Cleaning & Aggregation
  _Download NSW Road Crash Data and clean the dataset by: (1) handling missing values in severity and crash type columns, (2) standardizing date formats, (3) removing duplicate records based on crash ID, (4) converting speed zone to numeric type, (5) creating a new feature for crash hour from timestamp. Then aggregate crashes by local government area and severity level, calculating crash count, average number of vehicles involved, and percentage of fatal crashes. Export results to a clean CSV file._
  📦 Dataset: `NSW Road Crash Data — data.nsw.gov.au`
  📁 Submit as: `quest2_2026-12-28.py`
- [ ] ⚡ **Combined Quest:** Weather-Wildfire Correlation Analysis Pipeline
  _Build an end-to-end Python + SQL pipeline: (1) Use Python to load Australian Weather observations (temperature, humidity, rainfall) and Australian Wildfire dataset, clean and merge them by date and location (create a location matching function). (2) Store the merged dataset in a local SQLite database. (3) Write SQL queries to calculate: monthly fire incidence rates, correlation between temperature/rainfall and fire occurrences using window functions to calculate 7-day moving averages, and identify high-risk months/regions. (4) Export a summary report showing top 5 regions by fire risk and weather patterns that precede fires. Expected deliverables: cleaned CSV, SQLite database, SQL analysis file, and a summary report._
  📦 Dataset: `Australian Weather Observations (Bureau of Meteorology / Kaggle) + Australian Wildfire Dataset — Kaggle`
  📁 Submit as: `quest3_2026-12-28.py`
<!-- VRAB_QUESTS_END -->

---

### 📖 ABOUT
Data engineering learner building real projects from real data.
Currently raiding Australian government datasets and automating everything in sight.

> *"The weakest hunter can still clear the dungeon — if they keep showing up."*
