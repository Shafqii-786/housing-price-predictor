# 🏠 California House Price Prediction

Predicting California house prices using Machine Learning. Compared 4 models and **Random Forest** performed best with **80% accuracy**.

### 📊 Model Comparison

| Model | MSE | RMSE | R² Score |
| :--- | :--- | :--- | :--- |
| **Random Forest** | **0.2554** | **0.5054** | **0.80** |
| Gradient Boosting | 0.2940 | 0.5422 | 0.77 |
| Ridge Regression | 0.5558 | 0.7455 | 0.57 |
| Linear Regression | 0.5559 | 0.7456 | 0.57 |

### 🧠 Methodology - 5 Stages

**Stage 1: EDA -** Data ko samjha, Correlation Heatmap banaya. Pata chala `MedInc (Income)` ka price se sab se zyada relation hai (0.69).

**Stage 2: Preprocessing -** Data ko 80% Train / 20% Test me split kiya.

**Stage 3: Modeling -** 4 Models train kiye: Linear, Ridge, Random Forest, Gradient Boosting.

**Stage 4: Evaluation -** MSE, RMSE, R² se check kiya + Actual vs Predicted Graph + Feature Importance Graph banaya.

**Stage 5: Conclusion -** Best Model: Random Forest. Sample Prediction me Actual $47,700 vs Predicted $50,950 - sirf $3,250 ka farq.

### 🔑 Key Insight
**Median Income (MedInc) is the most important factor** for house price, followed by AveOccup & Location (Latitude/Longitude).

### 🛠️ Tech Stack
Python | Pandas | Scikit-Learn | Matplotlib | Seaborn | Google Colab
