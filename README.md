# ⚽ Beyond the Scoreboard: Football Player Performance Analytics

Performance analytics of football players across Europe's Big 5 leagues (Premier League, La Liga, Serie A, Bundesliga, Ligue 1) for the 2024–25 season.

## 📌 Project Overview

This project performs end-to-end exploratory data analysis (EDA) on real-world player performance data, covering data cleaning, statistical analysis (univariate, bivariate, multivariate), and 14+ visualizations to uncover patterns in how age, position, and league relate to on-field performance.

**Domain:** Sports Analytics

## 📊 Dataset

- **Source:** [Football Players Stats (2024–2025)](https://www.kaggle.com/datasets/hubertsidorowicz/football-players-stats-2024-2025), Kaggle
- **Original data compiled from:** [FBref.com](https://fbref.com)
- **Size:** 2,854 rows × 267 columns (original) → cleaned subset of 32 relevant columns
- **License:** Used for educational/non-commercial analysis purposes

## 🧹 What This Project Covers

1. **Data Loading & Overview** — shape, data types, initial inspection
2. **Data Pre-processing** — missing value handling, duplicate detection, filtering, derived feature creation
3. **Statistical Analysis** — univariate, bivariate, and multivariate analysis using correlation, groupby, crosstab, and pivot tables
4. **Visualizations** — 14+ charts (bar, histogram, scatter, heatmap, box plot, pie chart, swarm plot, jointplots, line charts, strip plot) built with Matplotlib and Seaborn
5. **Key Insights & Conclusion** — data-driven findings with recommendations for future analysis

## 🔑 Key Findings

- Expected Goals (xG) is a highly reliable predictor of actual scoring output (correlation = 0.93)
- Attacking output peaks around age 24, but this pattern is driven almost entirely by forwards — midfielder output stays stable across all ages
- Playing time remains elevated for nearly a decade longer than peak attacking output, suggesting clubs value experienced players beyond raw scoring
- The Bundesliga is the most attacking league; Serie A is the most defensively structured
- Defensive responsibility (tackles, cards) is shared almost equally between defenders and midfielders, not concentrated in defense alone

## 🛠️ Tools & Libraries

- Python 3
- Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

## 📂 Repository Structure

```
├── Sports_analysis_project.ipynb   # Main analysis notebook
├── players_data-2024_2025.csv      # Raw dataset which i downloaded from the source
├── requirements.txt                # Python dependencies
└── README.md
└── cleaned_playerlist.csv          # this csv contains selected 32 columns from 432 columns (selected for this analysis)
```

## ▶️ How to Run

1. Clone this repository
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Open `Sports_analysis_project.ipynb` in Jupyter Notebook or VS Code
4. Run all cells

## 👤 Author

[Muhammed Nabin] — Entri AI-Driven Data Analytics Course, Final Project
