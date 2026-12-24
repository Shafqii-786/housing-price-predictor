# 🏠 California House Price Prediction

Predicting California house prices using Machine Learning. Random Forest performed best with R2 Score: 0.80

## Model Comparison

| Model | MSE | RMSE | R² Score |
| :--- | :--- | :--- | :--- |
| **Random Forest** | **0.2554** | **0.5054** | **0.80** |
| Gradient Boosting | 0.2940 | 0.5422 | 0.77 |
| Ridge Regression | 0.5558 | 0.7455 | 0.57 |
| Linear Regression | 0.5559 | 0.7456 | 0.57 |

## Methodology - 5 Stages

**Stage 1: EDA -** Explored the data and created a Correlation Heatmap. Median Income (`MedInc`) showed the strongest correlation with house price (0.69).

**Stage 2: Preprocessing -** Split the data into 80% Train / 20% Test.

**Stage 3: Modeling -** Trained 4 models: Linear Regression, Ridge Regression, Random Forest, and Gradient Boosting.

**Stage 4: Evaluation -** Evaluated using MSE, RMSE, and R² Score, with Actual vs Predicted plot and Feature Importance analysis.

**Stage 5: Conclusion -** Best Model: Random Forest. Sample Prediction: Actual $47,700 vs Predicted $50,950.

## Feature Importance

| Feature | Importance |
| :--- | :--- |
| MedInc | 0.525 |
| AveOccup | 0.138 |
| Latitude | 0.089 |
| Longitude | 0.082 |
| HouseAge | 0.058 |
| AveRooms | 0.054 |
| Population | 0.028 |
| AveBedrms | 0.026 |

## Key Insight

**Median Income (MedInc) is the most important factor** for house price, followed by AveOccup and Location (Latitude/Longitude). Feature Importance makes the model explainable, not just accurate.

## How to Run

Open `House_Prediction.ipynb` in Google Colab and click **Runtime > Run all**.

## Tech Stack

Python | Pandas | Scikit-Learn | Matplotlib | Seaborn | Google Colab
