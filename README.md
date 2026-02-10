# Housing Price Prediction Analysis

## Overview
This project analyzes how income, housing characteristics, population, and coastal proximity influence housing prices. A regression model was built to predict housing values and evaluate key economic and geographic drivers.

## Business Objective
Understand which factors most strongly impact housing prices and develop a predictive model to estimate property values.

## Dataset
- 20,640 housing records
- Includes income, demographic, structural, and geographic variables
- Missing values handled during modeling

## Key Insights
- Median income is the strongest predictor of housing value
- Coastal proximity significantly increases property prices
- Inland properties consistently show lower housing values
- Adding housing features improves prediction accuracy
- Location features increase model performance further

## Modeling Results
- Income-only model R² ≈ 0.47
- Multi-feature model R² ≈ 0.57
- Model including location R² ≈ 0.64

Location and income together provide the strongest predictive power.

## Tools Used
- Python (Pandas, NumPy)
- Data Visualization (Matplotlib)
- Machine Learning (Scikit-learn)
- Regression Modeling

## Project Structure
- `housing-price-prediction-analysis.ipynb` → full analysis and modeling workflow
