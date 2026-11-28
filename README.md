# churn-prediction
python -m venv .venv
# Windows:  .venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate
pip install pandas numpy matplotlib scikit-learn jupyter
pip freeze > requirements.txt
# Customer Churn Prediction

## Problem
A telecom company loses money when customers leave (churn). This project
predicts whether a customer will churn, so the company can contact
at-risk customers early, for example with a discount.

## Data
- Target (y): `churned` (Yes / No)
- Features (X): `tenure_months`, `monthly_bill`, `contract`
- `customer_id` is only an identifier, so it is not used as a feature.

## Baseline
Predicting "No churn" for every customer gives 60% accuracy on the
sample data (3 of 5 customers). But it catches 0 of the 2 customers who
actually churned, so it is useless for the business. Accuracy alone is
not a good metric here.

## Status
- Day 1: loaded and inspected a sample CSV, computed the baseline.
- Next: work on the real Telco churn dataset.
