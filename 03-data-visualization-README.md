# 📊 Data Visualization — ODI Cricket Player Analysis

A capstone-style analysis of ODI cricket player statistics, built around feature engineering and storytelling through charts rather than just plotting for the sake of plotting.

## What's inside
- **Feature engineering:** derived `strike_rate`, `runs_per_match`, and `win_percentage` from raw counts to make players comparable
- **Player comparisons:** side-by-side breakdown of two star players (matches played, total runs, match awards) using grouped bar charts
- **Distribution & ranking charts:** average runs by country, top 10 players by match awards
- **Relationship analysis:** scatter plot of strike rate vs. runs per match to test whether aggression trades off against consistency
- **Correlation matrix:** heatmap across key performance metrics, paired with a short explanation of why correlation isn't causation
- **Consistent visual theme:** a single Seaborn theme applied across all charts instead of ad-hoc styling per plot

## Key takeaway
A chart is only useful if it answers a question. Every visualization here is paired with a short write-up explaining *why* that chart was chosen and what it shows — the goal was communication, not just plotting.

## Tools
Python, Pandas, Matplotlib, Seaborn
