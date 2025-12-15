CSGO Match Data Analysis

A comprehensive data analysis project for Counter-Strike: Global Offensive (CSGO) match data. This project analyzes team performance, player statistics, weapon usage, and map performance from professional CSGO matches.
The Grid platform is a gaming platform that hosts various events where players participate in gaming competitions, challenges, or tournaments. The dataset was created to analyze and understand player behavior, performance trends, and game-related patterns during these events. The platform may utilize this data to improve user experience, optimize game mechanics, or identify potential areas for enhancement in their gaming ecosystem.

The primary inspiration behind collecting this dataset is to gain insights into player behavior and performance during events on the Grid platform. By analyzing this data, the platform can make informed decisions on event design, prize structures, and game balancing to enhance player engagement and competitiveness.

📊 Dataset

This project uses the [CSGO Dataset by Alex Alman](https://www.kaggle.com/datasets/alexalman/csgo-dataset) from Kaggle.
The dataset is sourced directly from the Grid platform's servers. It likely includes real-time data generated during live gaming events, capturing player actions, scores, achievements, and other relevant metrics.

Dataset Structure:
- `_state.json` files: Match state information (teams, players, scores, statistics)
- `_events.jsonl` files: Detailed event-by-event data (kills, deaths, round events)

🚀 Features

Completed Analyses

1. Match Overview
- Match information extraction
- Team and player data loading
- Dataset exploration

2. Team Performance Analysis
- Kills, deaths, and K/D ratios
- Headshot percentages
- Win/loss statistics
- Performance comparisons

3. Player Statistics
- Individual player performance metrics
- Top players by kills, K/D ratio
- Assists and damage statistics
- Player performance visualizations

4. Weapon Analysis
- Weapon usage statistics
- Most effective weapons
- Weapon kill distributions
- Weapon popularity analysis

5. Map Analysis
- Team performance by map
- Map-specific statistics
- Comparative map analysis

6. Data Export
- Export all analyzed data to CSV files
- Organized export structure

Visualizations

- Team performance distributions
- Player K/D ratio analysis
- Weapon usage charts
- Map performance comparisons
- Win/loss team comparisons


📁 Project Structure

```
CSGO_Stats/
│
├── CSGO.ipynb Main analysis notebook
├── README.md This file
├── requirements.txt Python dependencies
│
├── _state.json Match state files (3 files)
├── _events.jsonl Event data files (3 files)
│
└── exports/ Exported CSV files
├── matches_summary.csv
├── teams_performance.csv
├── players_performance.csv
├── weapon_usage.csv
├── weapon_statistics.csv
└── map_performance.csv
```


```

2 Processes:
- Step 1-2: Setup and data loading
- Step 3-4: Match and team data extraction
- Step 5-6: Team performance analysis
- Step 7: Event data exploration
- Step 8-9: Player statistics
- Step 10: Win/loss analysis
- Step 11: Summary insights
- Step 12: Weapon analysis
- Step 13: Map analysis
- Step 14: Data export



- Team Performance: K/D ratios, headshot percentages, kill/death distributions
- Player Rankings: Top players by various metrics
- Weapon Statistics: Most used and most effective weapons
- Map Analysis: Performance breakdown by map
- Visualizations: Charts and graphs for all major analyses

📊 Key Metrics Analyzed

Team Metrics
- Total kills and deaths
- K/D ratio
- Headshot percentage
- Damage dealt/taken
- Match scores

Player Metrics
- Individual kills, deaths, assists
- K/D ratio
- Headshot accuracy
- Damage statistics

Weapon Metrics
- Total kills per weapon
- Weapon usage frequency
- Average kills per weapon

Map Metrics
- Team performance by map
- Average statistics per map
- Score distributions

