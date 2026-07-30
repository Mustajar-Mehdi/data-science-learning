# 🐼 Pandas — Top 500 Movies Analysis

Exploratory data analysis on a **Top 500 Movies (Ranked by Combined Critics & Audience Scores)** dataset, focused on filtering, cleaning, and aggregation.

## What's inside
- **Selection & filtering:** `loc` vs `iloc`, boolean filtering, multi-condition filters (`&`, `|`), `.str.contains()`, `.between()`
- **Cleaning:** handling missing values with `fillna()` (mode, median, and constant strategies depending on context) and `dropna()`
- **Feature extraction:** pulling numeric award counts out of messy text columns with `.str.extract()` + regex
- **Custom logic:** row-wise classification using `.apply()` with `lambda`
- **Aggregation:** `groupby()` + `agg()` to summarize directors by movie count and average rating, `explode()` to break out multi-genre rows before counting genre frequency
- **Sorting:** `sort_values()` for quick ranking (e.g. newest releases)

## Key takeaway
`groupby()` + `agg()` is the core of real-world tabular analysis — most interesting questions ("which director has the best average rating," "how many movies per genre") come down to split → apply → combine.

## Tools
Python, Pandas

## Dataset
[Top 500 Movies Ranked by Combined Critics and Audience Scores](https://www.kaggle.com/datasets/prashant0kumar7/top-500-movies-ranked-by-combined-critics) (Kaggle)
