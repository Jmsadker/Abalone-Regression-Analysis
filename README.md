# Abalone Regression Analysis

## Project Overview

This project develops and evaluates multiple linear regression models to predict the age of abalone using physical measurements from the Kaggle Abalone dataset.

The project was completed as part of a data science regression modeling assignment.

## Dataset

The dataset contains physical measurements and characteristics of abalone specimens.

**Predictor Variables:**
- Sex
- Length
- Diameter
- Height
- Whole Weight
- Shucked Weight
- Viscera Weight
- Shell Weight

**Target Variable:**
- Rings

## Modeling Approach

Two regression models were developed and evaluated:

1. **Full Multiple Regression Model:** Incorporates all available predictors.
2. **Reduced Multiple Regression Model:** Uses a smaller subset of predictors selected after examining statistical significance and multicollinearity.

## Model Evaluation

The models were evaluated using:
- R-squared and adjusted R-squared
- Statistical significance of regression coefficients
- Variance Inflation Factor (VIF)
- Residual analysis
- Normal Q-Q plots
- Durbin-Watson statistic
- Cook's Distance
- Validation Root Mean Squared Error (RMSE)

## Kaggle Competition

Both models were prepared for submission to the Kaggle Abalone competition.

Competition: https://www.kaggle.com/competitions/playground-series-s4e4

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Statsmodels
- Scikit-learn
- Matplotlib
- Seaborn
