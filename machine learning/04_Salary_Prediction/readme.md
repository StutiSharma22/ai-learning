# Salary Prediction Using Machine Learning

## Project Overview
This project aims to predict salary based on demographic and professional attributes using supervised machine learning regression techniques. It follows an end-to-end ML workflow, from exploratory data analysis to model evaluation and interpretation.

## Problem Statement
Predict an individual's salary using:
- Age
- Gender
- Education Level
- Job Title
- Years of Experience

**Target Variable:** Salary

## Dataset
- 375 initial records and 6 columns.
- 2 missing records identified.
- 50 duplicate records identified and removed.
- 174 unique job titles.

**Note:** The dataset was generated using large language models for educational purposes and may not represent real-world salary patterns.

## Methodology

**1. Exploratory Data Analysis**
- Analyzed numerical and categorical distributions.
- Investigated relationships between salary, age, experience, education, and gender.
- Used histograms, scatterplots, boxplots, and correlation heatmaps.

**2. Feature Engineering**
Created Age_Group, Experience_Level, Job_Seniority, Education_Rank, and Age_Experience.

Compared original and engineered features using Random Forest. Engineering produced a small MAE improvement but did not consistently improve other metrics. The original features were retained.

**3. Preprocessing**
- 80:20 train-test split.
- StandardScaler for numerical features.
- OneHotEncoder for categorical features.
- ColumnTransformer and Scikit-learn pipelines to ensure consistent preprocessing and reduce data leakage.

**4. Model Selection**
Compared Linear Regression, Decision Tree, and Random Forest using test metrics and 5-fold cross-validation. Random Forest delivered the strongest overall performance.

**5. Hyperparameter Tuning**
Used RandomizedSearchCV with 30 parameter combinations and 5-fold cross-validation, optimizing for MAE.

Best parameters:
- `n_estimators=300`
- `min_samples_split=5`
- `min_samples_leaf=1`
- `max_features='sqrt'`
- `max_depth=None`

## Key Results

**Final Tuned Random Forest Performance**

| Metric | Training | Testing |
|---|---:|---:|
| MAE | 5,808.71 | 9,798.58 |
| RMSE | 8,285.45 | 13,320.79 |
| R² | 0.9722 | 0.9061 |

The test R² of **0.9061** indicates that the model explains approximately 90.61% of the variance in the test data.

The training-test performance gap suggests some overfitting, but the model achieved promising results on unseen test data.

**Top Predictive Features**

| Feature | Importance |
|---|---:|
| Years of Experience | 30.53% |
| Age | 27.32% |
| Education – Bachelor's | 11.20% |
| Education – PhD | 5.41% |
| Education – Master's | 3.22% |

Residual analysis was also performed to examine prediction errors and potential systematic patterns. Feature importance indicates predictive contribution, not causation.

## Technologies Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.

## Key Learnings
- Evaluating feature engineering rather than assuming it improves performance.
- Building preprocessing pipelines and preventing data leakage.
- Comparing models using cross-validation.
- Optimizing hyperparameters systematically.
- Assessing overfitting and interpreting model predictions.

**Conclusion:** The tuned Random Forest achieved a test R² of 0.9061, demonstrating promising predictive performance on this educational dataset. Real-world application would require validation on representative salary data.
