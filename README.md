# Housing Price Predictor - Comparative Study

A supervised machine learning workflow using Python and Scikit-Learn to compare regression models on the California Housing dataset.

## What I Did
- Loaded and prepared the California Housing dataset
- Split the data into 80% training and 20% testing sets (`random_state=42`)
- Trained and compared 4 regression models: Linear Regression, Ridge, Random Forest, and Gradient Boosting
- Evaluated models using Mean Squared Error (MSE) and Root Mean Squared Error (RMSE)

## Results

| Model | MSE | RMSE |
| :--- | :--- | :--- |
| Linear Regression | 0.5559 | 0.7456 |
| Ridge | 0.5558 | 0.7455 |
| Random Forest | 0.2554 | 0.5054 |
| Gradient Boosting | 0.2940 | 0.5422 |

**Best Model:** Random Forest — reduced MSE from ~0.5559 down to 0.2554 on the test set.

## Tools
Python, NumPy, Pandas, Scikit-Learn
