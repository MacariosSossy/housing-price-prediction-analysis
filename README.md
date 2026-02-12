# Housing Price Prediction Analysis

## Overview
This project analyzes housing market data to identify the key economic and geographic factors that influence property prices. A regression modeling approach was used to estimate housing values and understand what drives price variation across regions.

The goal is not only prediction accuracy, but uncovering insights that support valuation, investment, and market analysis.

## Business Problem
Housing prices vary due to income levels, housing characteristics, population density, and geographic desirability. Understanding these drivers helps support better pricing strategies, investment planning, and risk assessment.

## Dataset
- 20,640 housing records
- Includes economic, demographic, structural, and geographic variables
- Target variable: median house value
- Missing values handled during modeling preparation

## Project Workflow

### 1. Exploratory Data Analysis
- Examined relationship between income and housing value
- Analyzed price differences across coastal vs inland locations
- Investigated structural housing and population features

### 2. Data Preparation
- Cleaned missing values
- Selected key economic and housing variables
- Encoded geographic location features

### 3. Modeling
Three regression models were developed:
- Income-only model
- Multi-feature structural model
- Full model including geographic proximity

### 4. Model Performance
- Income-only model R² ≈ 0.47
- Multi-feature model R² ≈ 0.57
- Full model including location R² ≈ 0.64

Including geographic variables significantly improved predictive performance, highlighting location as a major value driver.

### 5. Key Insights
- Median income is the strongest economic predictor of housing prices
- Coastal proximity significantly increases property value
- Inland properties consistently show lower valuation
- Structural housing features improve prediction when combined with income

### 6. Business Implications
- Housing affordability is strongly linked to income distribution
- Geographic desirability drives pricing differences
- Market valuation requires both economic and location-based analysis

## Tools & Technologies
- Python
- Pandas & NumPy
- Matplotlib
- Scikit-learn
- Linear Regression

## Project Structure
- `housing-price-prediction-analysis.ipynb` → full analysis and modeling workflow

## Author
Macarios Sossy
