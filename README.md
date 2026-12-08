
# Automobile Fuel Efficiency Prediction Using Regression

## Project Overview

This project focuses on predicting automobile fuel efficiency (Miles Per Gallon - MPG) using Machine Learning regression algorithms.

The automobile industry considers several vehicle specifications, such as weight, horsepower, engine displacement, cylinders, acceleration, and model year, to understand vehicle fuel consumption.

The objective of this project is to analyze these factors and build regression models that predict the fuel efficiency of vehicles based on their specifications.

## Business Problem

Lack of Accurate Fuel Efficiency Prediction and Analysis in the Automobile Industry.

Predicting vehicle fuel efficiency is important for understanding fuel consumption and comparing the performance of different automobiles.

This project uses machine learning regression techniques to predict MPG based on vehicle-related attributes.

## Dataset Information

- Dataset: Auto MPG Dataset
- Target Variable: MPG (Miles Per Gallon)
- Problem Type: Regression

### Features Used

| Feature | Description |
|---|---|
| Cylinders | Number of engine cylinders |
| Displacement | Engine displacement |
| Horsepower | Engine horsepower |
| Weight | Vehicle weight |
| Acceleration | Vehicle acceleration |
| Model Year | Year of vehicle manufacture |
| Origin | Vehicle origin |
| Brand | Vehicle manufacturer |

**Target Variable:** MPG

## Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- SciPy
- Joblib
- Jupyter Notebook

## Project Workflow

1. Importing required libraries
2. Loading the dataset
3. Data exploration and understanding
4. Checking missing values
5. Handling missing values using median imputation
6. Detecting outliers using the IQR method
7. Handling outliers using clipping
8. Exploratory Data Analysis (EDA)
9. Data preprocessing
10. Encoding categorical variables using One-Hot Encoding
11. Separating independent and dependent variables
12. Train-test splitting
13. Building regression models
14. Model evaluation
15. Regression assumption checking
16. Hyperparameter tuning using GridSearchCV
17. Cross-validation
18. Predicting MPG for new vehicle data
19. Saving trained models using Joblib

## Regression Algorithms Implemented

### 1. Simple Linear Regression
Used vehicle weight as an independent variable to predict MPG.

### 2. Multiple Linear Regression
Used multiple vehicle specifications to predict fuel efficiency.

### 3. Polynomial Regression
Applied polynomial feature transformation to capture nonlinear relationships between vehicle attributes and MPG.

### 4. Ridge Regression
Applied L2 regularization to reduce model complexity and control overfitting.

### 5. Lasso Regression
Applied L1 regularization to reduce less important feature coefficients.

### 6. ElasticNet Regression
Combined L1 and L2 regularization techniques to improve model performance.

## Model Evaluation Metrics

The regression models were evaluated using the following metrics:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Training R² Score
- Testing R² Score
- 5-Fold Cross-Validation

## Hyperparameter Tuning

GridSearchCV was used to identify suitable hyperparameters for regularization models.

The following parameters were explored:

- Ridge Regression: Alpha
- Lasso Regression: Alpha
- ElasticNet Regression: Alpha and L1 Ratio

Polynomial Regression was also evaluated with different polynomial degrees to understand model complexity and performance.

## Regression Assumption Checking

The following regression assumptions were explored:

- Linearity
- Normality of residuals
- Homoscedasticity (Equal Variance)

Residual plots and distribution plots were used for visual analysis.

## Prediction on New Data

The trained regression models were used to predict the fuel efficiency of a new vehicle using its specifications, including cylinders, displacement, horsepower, weight, acceleration, model year, and origin.

The trained model was also saved using Joblib for future use.

## Key Learnings

- Understood the complete regression workflow.
- Performed data cleaning and preprocessing.
- Handled missing values and outliers.
- Explored relationships between vehicle features and MPG.
- Implemented different regression algorithms.
- Understood regularization techniques (Ridge, Lasso, and ElasticNet).
- Evaluated models using regression metrics.
- Performed hyperparameter tuning using GridSearchCV.
- Applied cross-validation for model evaluation.
- Explored regression assumptions.
- Learned to save and reuse trained machine learning models.

## Conclusion

This project demonstrates the application of different machine learning regression techniques to predict automobile fuel efficiency.

By implementing Linear, Multiple Linear, Polynomial, Ridge, Lasso, and ElasticNet Regression, the project provides practical experience in model building, evaluation, regularization, and prediction.

## Future Improvements

- Improve model performance through feature engineering.
- Compare regression models using evaluation metrics.
- Optimize hyperparameters for better generalization.
- Develop an interactive application for vehicle MPG prediction.
