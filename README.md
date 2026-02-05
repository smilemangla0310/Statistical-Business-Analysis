
# Statistical Analysis & Hypothesis Testing Project

This project performs statistical analysis on customer business data to evaluate relationships between tenure, charges, and contract types using hypothesis testing and regression.

## Objective
To apply statistical techniques to analyze variable relationships and validate them using formal hypothesis tests and confidence intervals.

## Methods Used
- Descriptive statistics
- Distribution & normality testing (Shapiro-Wilk)
- Correlation analysis (Pearson)
- Two-sample t-test
- ANOVA test
- 95% Confidence intervals
- Linear regression
- R² model evaluation

## Key Findings
- MonthlyCharges is not normally distributed
- No significant correlation between Tenure and TotalCharges
- No significant difference between low vs high tenure groups
- Contract type does not significantly affect MonthlyCharges
- Linear regression shows poor predictive power (negative R²)

## Repository Structure
statistical_analysis.ipynb      → main analysis notebook
business_data.csv               → dataset
statistical_report.pdf          → final written report
requirements.txt                → dependencies
hypothesis_tests_results.txt    → statistical test outputs

## How to Run

Install dependencies:

```

pip install -r requirements.txt

```

Run notebook:

```

jupyter notebook statistical_analysis.ipynb

```

## Tools & Libraries
Python, Pandas, NumPy, SciPy, Scikit-learn, Matplotlib, Seaborn

---

**Project Type:** Statistical Analysis & Hypothesis Testing  
**Submission Ready**
```
