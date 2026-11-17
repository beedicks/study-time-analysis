# Study Time vs. Final Grades

Does more study time mean better grades? This Jupyter notebook explores the question with 395 secondary-school math students from the UCI Student Performance dataset.

**Finding:** the link is weak. The correlation between weekly study time and final grade is **r = 0.098**, so study time explains about 1% of the variation in grades. Average grades rise only from about 10.0 to 11.4 (out of 20) across the four study-time groups.

| Weekly study time | Students | Mean grade | Median grade |
|---|---|---|---|
| Under 2 hours | 105 | 10.05 | 10 |
| 2 to 5 hours | 198 | 10.17 | 11 |
| 5 to 10 hours | 65 | 11.40 | 12 |
| Over 10 hours | 27 | 11.26 | 12 |

## What's in the notebook

- Loading and exploring the data with pandas
- Scatter plot and regression trend line with seaborn
- Correlation and group averages
- Written analysis of patterns, outliers (38 students scored 0) and limits: self-reported study time, coarse categories, and correlation versus causation

## Run it

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook study_time_analysis.ipynb
```

## Data

`student-mat.csv` comes from the [UCI Student Performance dataset](https://archive.ics.uci.edu/dataset/320/student+performance) (Cortez and Silva, 2008), licensed CC BY 4.0.

## About

Created by Brian Dixon for an applied AI course at Harper College, Fall 2026.
