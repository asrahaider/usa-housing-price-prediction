# USA Housing Price Prediction

Linear regression model predicting housing prices based on area-level economic and property characteristics.

## Overview

This project builds a regression model to predict housing prices using demographic and property features, evaluating model accuracy and identifying which factors most influence price.

## Dataset

USA Housing dataset (Kaggle), containing 5,000 records with average area income, house age, number of rooms/bedrooms, and area population, alongside actual sale price.

## Methods

- Cleaned dataset (dropped non-predictive address field)
- Split data into training (80%) and test (20%) sets
- Trained a Linear Regression model
- Evaluated using MAE, RMSE, and R²
- Visualized actual vs. predicted prices and feature-level impact on price

## Results

- **R² Score: 0.918** — model explains ~92% of price variation
- **MAE: $80,879**
- **RMSE: $100,444**
- Strongest positive predictors of price: average house age, number of rooms, and area income

## Files

- `housing_price_prediction.ipynb` — Full analysis and modeling notebook
- `actual_vs_predicted.png` — Model prediction accuracy visualization
- `feature_coefficients.png` — Feature impact on housing price

## Tools

Python, pandas, scikit-learn, matplotlib
