# NYC Restaurant Inspection Analysis
### Analysing 278,000+ real NYC health inspection records to uncover what actually predicts restaurant survival

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat&logoColor=white)

---

## Project Overview

New York City has over 27,000 active restaurants and the most brutal health inspection system in the world. Every restaurant is inspected at least once a year. Every violation is recorded. Every score is public.

This project analyses 278,382 real inspection records from NYC's Department of Health (2007–2026) to answer one question:

> *"What actually determines whether a restaurant survives NYC's health inspection system?"*

**Dataset:** NYC DOHMH Restaurant Inspection Results (NYC Open Data)
**Tool:** Python (Pandas, Matplotlib, Seaborn)
**Records analysed:** 278,382 inspections across 27,649 restaurants

---

## Key Findings at a Glance

| Finding | Insight |
|---|---|
| 🏙️ Queens has the worst scores | Median score of 23 - highest in NYC despite not being the most famous borough |
| 🍛 Bangladeshi cuisine scores worst | Median score of 36 - nearly double the city median of 20 |
| 🍔 Fast food scores best | Hamburgers and Donuts median score of 12 - corporate standardisation wins |
| 📈 Scores getting worse every year | Median score rose from 17 (2022) to 23 (2026) - post-COVID decline |
| ⚠️ Manhattan isn't the worst | Raw counts mislead - normalised per restaurant, Manhattan is actually the safest |
| 🔄 Raw numbers lie | Queens has 6.27 critical violations per restaurant vs Manhattan's 5.21 |

---

## Analysis

### Finding 1 - Borough Scores
Manhattan appears to have the most violations in raw numbers — but it also has the most restaurants (10,850). When normalised per restaurant, Queens is actually the most dangerous borough (6.27 critical violations per restaurant) while Manhattan is the safest (5.21).

**Lesson:** Raw counts without normalisation tell the wrong story. Always account for sample size.

### Finding 2 - Cuisine Type Matters
Bangladeshi restaurants score the worst (36), followed by Filipino (32), Creole (31) and African (31). Fast food chains Hamburgers (12), Donuts (12) score the best.

This reflects a resource gap between small immigrant-owned restaurants and large corporate chains with dedicated compliance teams and standardised training.

### Finding 3 - Restaurants Are Getting Worse Post-COVID
Median inspection scores have risen consistently from 17 in 2022 to 23 in 2026 meaning restaurants are getting dirtier, not cleaner. This post-COVID trend likely reflects staff turnover, supply chain disruption, and reduced compliance training during the pandemic recovery period.

### Finding 4 - The Normalisation Lesson
Before normalisation: Manhattan looks worst (56,501 critical violations)
After normalisation: Manhattan is best (5.21 per restaurant)

This mirrors a finding from my Airbnb project - the "$1,379 most expensive listing" became competitively priced when normalised per person. The pattern repeats: **raw numbers without context are misleading.**

---

## Data Cleaning

| Step | Action | Rows Affected |
|---|---|---|
| Selected relevant columns | Kept 11 of 27 columns | - |
| Removed missing values | Dropped rows missing SCORE, ACTION, INSPECTION TYPE | ~17,000 |
| Removed fake borough | Dropped rows where BORO = '0' | 313 |
| Fixed date types | Converted INSPECTION DATE to datetime | - |
| Filtered low-data years | Kept only years with 10,000+ inspections for trend analysis | - |

---

## Python Skills Demonstrated

```python
# Data manipulation
pd.read_csv() · .groupby() · .agg() · .sort_values() · .value_counts()
.dropna() · .merge() · .reset_index() · .nunique() · .dt.year

# Feature engineering  
critical_rate['violations_per_restaurant'] = critical_count / restaurant_count

# Visualisation
sns.barplot() · plt.plot() · plt.xticks()
plt.figure() · plt.tight_layout() · horizontal bar charts · line charts
```

---

## Project Structure

```
nyc-restaurant-analysis/
├── README.md
└── nyc_restaurant_analysis.ipynb
```

---

## About This Project

Part of my analytics portfolio built during the final trimester of my Master's in Business Analytics at Deakin University. This is Project 3 of 3 the dataset is real, the findings are real, and every line of code was written and understood by me.

The most important finding wasn't in the data it was methodological: **normalisation changes everything.** A pattern I first noticed in Airbnb pricing (Project 2) appeared again here with restaurant violations. That cross-project insight is the kind of thing that only comes from doing the work.

---

*Dataset: NYC Open Data - DOHMH Restaurant Inspection Results*
*Analyst: Gauri Bawa | Master's in Business Analytics | Based in Australia*
