# California Housing Price Prediction

## 1. Project Overview

This project focuses on predicting median house values in California using machine learning and statistical analysis.

The objective is to understand the factors influencing house prices, explore relationships between housing features, and develop a Linear Regression model to predict median house values.

The project also examines the assumptions of Linear Regression and evaluates model reliability through residual diagnostics and statistical tests.

## 2. Business Problem

Accurately estimating house prices can help buyers, sellers, and real estate stakeholders make informed decisions.

The goal of this project is to:
- Identify important factors influencing housing prices.
- Understand relationships between numerical housing features.
- Develop a regression model to predict median house values.
- Evaluate model performance and investigate violations of regression assumptions.

## 3. Dataset

**Dataset:** California Housing Dataset  
**Source:** [Kaggle – California Housing Dataset by Wasiq Ali Yasir.](https://www.kaggle.com/datasets/wasiqaliyasir/housing-details-dataset)

**Target Variable:** `median_house_value`

The target variable represents the median house value.

The dataset contains numerical housing-related features describing demographic, geographical, and property characteristics.

Note: The dataset used in this project is the Kaggle version, not necessarily identical to the original Scikit-learn California Housing dataset.

## 4. Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## 5. Project Workflow

### Step 1: Data Understanding and Exploration
- Dataset inspection using `head()`, `info()`, and `describe()`.
- Checking dataset dimensions and data types.
- Identifying missing values and duplicate records.
- Understanding feature distributions.
- Analyzing target variable distribution.

### Step 2: Exploratory Data Analysis (EDA)
- Univariate analysis using histograms and distribution plots.
- Outlier investigation using boxplots and the IQR method.
- Bivariate analysis to understand feature relationships.
- Correlation analysis using a heatmap.
- Identifying relationships between predictors and the target variable.

### Step 3: Data Preprocessing
- Handling missing values.
- Investigating and treating outliers.
- Splitting data into training and testing datasets.
- Applying feature transformations where required.
- Feature scaling.
- Feature engineering and feature selection.

### Step 4: Model Development

Linear Regression is used as the primary regression algorithm.

The model is developed to understand the relationship between independent variables and median house values.

### Step 5: Model Evaluation

Model performance is assessed using regression evaluation metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)
- Adjusted R-squared

### Step 6: Regression Diagnostics

Additional statistical analysis is performed to evaluate Linear Regression assumptions.

**Residual Analysis**
- Residuals versus fitted values plot.
- Residual distribution.
- Q-Q plot for normality assessment.
- Investigation of heteroscedasticity.

**Multicollinearity**
- Variance Inflation Factor (VIF).
- Investigation of relationships among independent variables.

**Statistical Inference**
- Ordinary Least Squares (OLS) regression.
- Interpretation of regression coefficients and statistical significance.
- HC3 heteroscedasticity-robust standard errors.

## 6. Key Statistical Findings

An OLS regression analysis using robust HC3 standard errors produced the following results:

| Metric | Result |
|---|---:|
| Observations | 15,967 |
| Predictors | 7 |
| R-squared | 0.592 |
| Adjusted R-squared | 0.592 |

The model explains approximately 59.2% of the variation in median house values on the dataset used for this analysis.

HC3 robust standard errors are used to obtain more reliable statistical inference in the presence of potential heteroscedasticity.

## 7. Project Learnings

Through this project, I am developing a deeper understanding of:

- Exploratory Data Analysis.
- Data preprocessing and feature engineering.
- Linear Regression and its mathematical foundations.
- Regression evaluation metrics.
- Multicollinearity and VIF.
- Regression assumptions and residual diagnostics.
- Heteroscedasticity and robust standard errors.
- Statistical interpretation of regression results.

## 8. Conclusion

This project explores an end-to-end regression workflow for California housing price prediction.

Beyond developing a predictive model, the focus is on understanding the mathematical and statistical foundations of Linear Regression, evaluating its assumptions, interpreting results, and identifying areas for improvement.
