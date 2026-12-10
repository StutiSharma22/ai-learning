
# Ames Housing Price Prediction

## 1. Project Overview

This project aims to develop a machine learning regression model to predict residential property sale prices using the Ames Housing Dataset. The dataset contains 2,930 observations and 82 variables describing property characteristics such as size, quality, construction, garage, basement, and location.

The project explores an end-to-end machine learning workflow, from exploratory data analysis and preprocessing to feature engineering, model optimization, and evaluation.

## 2. Problem Statement

- **Objective:** Predict residential property sale prices.
- **Type:** Supervised Learning – Regression.
- **Target Variable:** `SalePrice`.
- **Dataset:** Ames Housing Dataset.

## 3. Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## 4. Project Workflow

### Exploratory Data Analysis (EDA)

- Examined dataset structure, data types, and missing values.
- Analyzed numerical and categorical feature distributions.
- Investigated the target variable distribution.
- Explored relationships between property characteristics and SalePrice.
- Examined correlations and skewness in numerical features.

### Data Preprocessing

- Separated input features and target variable.
- Performed an 80:20 train-test split (2,344 training and 586 testing observations).
- Handled missing values using zero replacement, category replacement, median imputation, and most-frequent imputation, depending on feature meaning.
- Visually investigated potential outliers using box plots.

### Feature Engineering

Explored multiple numerical feature engineering techniques:

- **Log Transformation:** Applied `log1p()` to selected highly skewed features.
- **Domain-Based Features:** Created House Age, Years Since Remodel, Total Living Area, and Total Porch Area SF.
- **Ratio Features:** Created Basement Ratio, Bedroom Density, and Garage Density.
- **Interaction Features:** Created Quality_LivingArea, Quality_Garage, and Age_Quality.
- **Polynomial Features:** Generated squared and interaction terms using living area and overall quality.
- **Binning:** Grouped house ages into New, Recent, Old, and Very Old categories.
- **Scaling:** Applied standardization to numerical features.

### Multicollinearity and Encoding

Used correlation analysis and Variance Inflation Factor (VIF) to identify redundant features. Removed selected highly correlated variables and overlapping features.

Categorical variables were encoded using OneHotEncoder, resulting in 347 model input features.

### Model Development and Optimization

Developed a baseline Linear Regression model and experimented with engineered features individually and in combination.

Compared Linear Regression, Ridge Regression, and Lasso Regression using five-fold cross-validation. GridSearchCV was used to tune regularization parameters.

## 5. Feature Engineering Findings

Quality_Garage (Overall Qual × Garage Cars) improved test R² from 0.8969 to 0.8982 when added to the baseline model.

Other engineered features were evaluated, but did not consistently improve predictive performance.

The feature-engineered model also improved mean cross-validation R² from 0.8323 to 0.8383.

## 6. Final Model Performance

**Selected Model: Lasso Regression**

| Metric | Test Result |
|---|---:|
| R² | 0.9013 |
| MAE | 15,379.50 |
| RMSE | 28,134.37 |

The model achieved a training R² of 0.9273 and testing R² of 0.9013, indicating a relatively small generalization gap.

## 7. Conclusion

Lasso Regression achieved the best overall test performance among the three evaluated regression models.

This project provided practical experience in exploratory data analysis, missing-value treatment, numerical feature engineering, multicollinearity analysis, categorical encoding, regularization, cross-validation, and regression model evaluation.

It demonstrates the importance of combining domain knowledge, experimentation, and quantitative evaluation when developing machine learning models.

## 8. Key Learnings

- Understanding and preprocessing real-world datasets.
- Creating meaningful numerical features.
- Identifying and addressing multicollinearity.
- Applying regularization to regression models.
- Performing hyperparameter tuning and cross-validation.
- Evaluating model performance using R², MAE, and RMSE.
