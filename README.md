# Craigslist Housing Rental Analysis

This project fits and compares several linear regression models to predict Craigslist rental prices from housing features.

## Purpose

The goal is to determine which variables best explain rental price and which model performs best for out-of-sample prediction.

## Data

The dataset includes:
- `price`
- `type`
- `sqfeet`
- `beds`
- `baths`
- `comes_furnished`
- `laundry_options`
- `parking_options`
- `smoking_allowed`
- `cats_allowed`
- `dogs_allowed`

## Models

The project compares these models:
1. `model1`: `price ~ type + sqfeet + beds + baths`
2. `model2`: adds furnishing, laundry, parking, and smoking variables
3. `model3`: adds pet policy variables
4. `model4`: an improved model with interaction and polynomial terms

## Evaluation

Models are compared using:
- R-squared
- Adjusted R-squared
- ANOVA F-test
- Log-likelihood
- AIC
- BIC
- Predicted RMSE on a train/test split

## Main Findings

- `model3` extends `model2` with pet-policy predictors.
- `model4` adds nonlinear structure through interaction and polynomial terms.
- Lower PRMSE indicates better out-of-sample prediction.

## Files

- `script.py`: main analysis script
- `craigslist.csv`: input dataset
- `README.md`: project overview

## How to Run

1. Make sure `craigslist.csv` is in the project folder.
2. Run the script:

```bash
python script.py
```

## Notes

- The train/test split depends on the random seed.
- Results may change slightly if the seed is changed.
