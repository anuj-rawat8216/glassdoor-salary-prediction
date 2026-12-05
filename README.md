# Glassdoor Tech Salary Prediction
Predicts average salary from Glassdoor job postings (2017-18).

## Files
- Glassdoor_Salary_Prediction.ipynb: analysis, statistics, models
- glassdoor_jobs.csv: input data

## Run
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
Then run the notebook from top to bottom.

## Result
Random Forest (chosen by cross-validation): test MAE 25.2K, RMSE 34.4K, R2 0.27; mean baseline MAE 31.1K.
