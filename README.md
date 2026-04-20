### House Price Prediction (Kaggle)

### Overview
This project predicts house prices using the Kaggle House Prices dataset.
Built a full ML pipeline including preprocessing, feature engineering, and model ensembling.

---

### Objective
- Predict SalePrice from structured data
- Optimize performance using boosting models and blending

---

### Pipeline

### Data Preprocessing
- Removed ID column
- Log-transformed SalePrice

### Missing Value Handling
- Filled categorical NA with "None"
- Filled numerical NA with 0
- Used neighborhood median for LotFrontage

### Feature Engineering
- Combined train + test
- Label encoding + One-hot encoding
- Features increased from 79 → 222

---

### Models Used
- Ridge Regression
- Gradient Boosting
- XGBoost (tuned)
- LightGBM
- Random Forest

---

### Results
- Best CV RMSE: ~0.1196
- Public Leaderboard Score: **0.12207**

---

### Key Learnings
- Boosting models outperform bagging
- Feature engineering is critical
- Hyperparameter tuning gives major gains
- Blending improves performance

---

### Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- LightGBM

---

### Author
Vivek D H