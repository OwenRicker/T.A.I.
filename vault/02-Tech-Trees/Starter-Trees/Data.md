---
type: starter-tree
tree: Data
---

# Starter Tree — Data (analysis → engineering/ML forks)

Roots into Foundations: Programming Fundamentals, Working with Data Files, Intro to Databases & SQL.

- **Python for Data** (1, Programming Fundamentals | 8h) — notebooks, environments, pandas basics: load/inspect/filter/group
- **SQL for Analysis** (1, Intro to Databases & SQL | 8h) — aggregations, window functions, CTEs, answering business questions
- **Data Cleaning** (2, Python for Data | 6h) — missing values, types, duplicates, outliers, tidy data
- **Data Visualization** (2, Python for Data | 6h) — chart choice, matplotlib/plotly or a BI tool, honest axes, telling a story
- **Statistics Essentials** (2, Python for Data | 10h) — distributions, sampling, confidence intervals, hypothesis tests, correlation vs causation
- **Exploratory Analysis Project** (3, Data Cleaning + Data Visualization + SQL for Analysis | 10h) — full EDA on a real dataset with a written narrative

**Analyst fork**
- **Dashboards & Reporting** (4, Exploratory Analysis Project | 6h) — one BI tool, metrics that matter, refresh/live data
- **A/B Testing & Experiments** (4, Statistics Essentials + Exploratory Analysis Project | 6h) — experiment design, power, common pitfalls

**Engineering fork**
- **Data Pipelines** (4, Exploratory Analysis Project | 8h) — batch ETL/ELT, scheduling (cron → an orchestrator), idempotent loads
- **Data Warehousing** (5, Data Pipelines + SQL for Analysis | 8h) — dimensional modeling, one warehouse (BigQuery/Snowflake/DuckDB), dbt-style transforms

**ML fork**
- **ML Fundamentals** (4, Statistics Essentials + Data Cleaning | 12h) — train/test, overfitting, regression & classification with scikit-learn, evaluation metrics
- **Applied ML Project** (5, ML Fundamentals | 12h) — end-to-end: problem framing, features, model, honest evaluation, simple deployment
- **Neural Networks Intro** (5, ML Fundamentals | 10h) — how they work, one framework (PyTorch), fine-tuning vs training, when NOT to use them
