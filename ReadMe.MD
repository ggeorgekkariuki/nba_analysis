# 🏀 NBA Analysis Project

## 📌 Purpose
This project is all about **analyzing NBA performance data** — separating **regular season** and **playoffs** to see who the true MVPs are, which teams dominate, and how efficiency shifts when the lights get brighter.  
Think of it as a **data science playbook**: from raw stats ingestion → transformation → exploration → visualizations → dashboard storytelling.

---

## 🛠️ Technologies & Languages Used
- **Databricks** (ETL, SQL queries, dashboard assembly)
- **SQL** (aggregation, window functions, ranking)
- **Python** for advanced visualizations (matplotlib / seaborn / plotly)
- **Delta Tables** for clean, deduplicated storage
- **GitHub** for version control and portfolio sharing

---

## 📂 File Structure
NBA Analysis/ │ 

├── ETL/ 

│ ├── Ingestion/ # Pulling raw NBA stats into Delta tables 

│ ├── Transformation/ # Cleaning, deduplication, splitting regular vs playoffs 

└── Exploration/ # Analyst-style queries to validate metrics 

├── Visualisations/ 

│ ├── Top10Scorers.sql # Query + chart for top scorers (regular & playoffs) 

│ ├── TeamAverages.sql # Team-level points, assists, rebounds 

│ ├── EfficiencyBarChart.sql # FG%, 3P%, FT% distributions 

│ ├── StandoutPlayers.sql # Players outperforming team averages 

│ ├── Dashboard/ 

├── screenshots/ # Placeholder for dashboard screenshots

├── ReadMe.MD

---

## 📊 Highlights of Each File
- **Ingestion Notebook:** Pulls raw NBA stats into Databricks Delta tables.  
- **Transformation Notebook:** Cleans data, handles duplicates, separates regular season vs playoffs.  
- **Exploration Notebook:** Senior analyst queries to validate metrics and logic.  
- **Visualisations Folder:** Contains polished queries for charts (Top scorers, Team averages, Efficiency, Standouts) and the Dashboard

---

## 🖼️ Dashboard Screenshot
Here’s where the magic happens — the **NBA Analysis Dashboard** that ties it all together:

![Dashboard Screenshot Placeholder](screenshots/Dashboard%20ScreenShot.png)

---

## 🚀 Getting Started
Want to run this project yourself? Here’s the playbook:

1. **Clone the repo:**
   ```bash
   git clone https://github.com/yourusername/nba-analysis.git
   cd nba-analysis
