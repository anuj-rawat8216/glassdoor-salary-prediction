# Glassdoor Tech Salary Prediction

Predicting average salaries for tech job postings using Glassdoor data (2017-18).

## Problem Statement
1. How does salary vary by job position?
2. What is the impact of company size on salary?
3. How do salaries differ by location?
4. Can we predict salary from job attributes?

## Business Context
- **Job seekers:** understand expected salary ranges
- **Employers:** set competitive salaries
- **Recruiters:** benchmark offers
- **Researchers:** study salary trends

## Dataset
- 956 rows and 15 columns
- 600 rows after removing duplicates
- 467 rows with salary information
- Target: `avg_salary` (USD thousands per year)

## Workflow
1. Data loading and exploration
2. Cleaning: duplicates, missing values, hourly to yearly pay
3. Feature engineering: role, seniority, state, company age, skills
4. Outlier check using the IQR rule
5. Visualizations
6. Hypothesis testing (Kruskal-Wallis and Mann-Whitney U)
7. Model building with 5-fold cross-validation
8. Evaluation and feature importance

## Key Findings
| Area | Median salary |
|---|---|
| Data Scientist | $111.5K |
| Data Engineer | $98.5K |
| Analyst | $65K |
| San Francisco | $134.5K |
| New York | $104.5K |
| Austin (only 5 postings) | $105.5K |

- Company size does not show a straight-line relationship with salary.
- Role, seniority and state are the most important model features.

## Model Results
Models compared: mean baseline, Ridge, Random Forest and Gradient Boosting.

Random Forest had the lowest cross-validation MAE, only slightly better than Ridge.

| Metric (test set) | Value |
|---|---|
| MAE | 25.2K |
| RMSE | 34.4K |
| R² | 0.27 |
| Baseline MAE | 31.1K |

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn

## Project Files
- `Glassdoor_Salary_Prediction.ipynb`: analysis and models
- `glassdoor_jobs.csv`: dataset
- `README.md`: project overview

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn joblib jupyter
jupyter notebook Glassdoor_Salary_Prediction.ipynb
```

## Limitations
- Small and old dataset (US, 2017-18)
- Salaries are Glassdoor estimates
- Very few DevOps and Software Engineer postings
- Modest R², so predictions are rough estimates

## Future Improvements
- Newer and larger data
- Text features from job descriptions
- Hyperparameter tuning
- Streamlit app with Gemini API

## Author
**Anuj Rawat**
[GitHub](https://github.com/anuj-rawat8216) | [LinkedIn](https://www.linkedin.com/in/anujr8216/)
