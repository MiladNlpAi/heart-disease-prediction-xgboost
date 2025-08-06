# Cardiovascular Disease Prediction with XGBoost

Predicting the risk of cardiovascular disease (CVD) using a cleaned and enriched dataset, advanced feature engineering, and a tuned XGBoost model with visual analytics.

---

## 📁 Dataset

- Source: [Kaggle - Cardiovascular Disease Dataset](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset)
- Features: Demographic, physical, and behavioral health data
- Target: `cardio` (1 = has disease, 0 = no disease)

---

## 🧪 Objective

To build a machine learning pipeline capable of:
- Cleaning and preparing real-world clinical data
- Engineering meaningful features like BMI, MAP, and Pulse Pressure
- Training and optimizing an **XGBoost** model
- Evaluating with key metrics: Accuracy, Recall, F1, ROC-AUC
- Visualizing distributions, correlations, model behavior, and performance

---

## ⚙️ Project Workflow

Data Loading & Cleaning

Outlier Removal using Quantiles

Feature Engineering (BMI, Pulse Pressure, MAP)

One-Hot Encoding & Scaling via Pipeline

Model Training using XGBoost + RandomizedSearchCV

Evaluation on Test Set

Visualization & Interpretation

---

## 📈 Final Model Performance

| Metric       | Value   |
|--------------|---------|
| Accuracy     | ~0.73   |
| Recall       | ~0.68   |
| Precision    | ~0.75   |
| F1 Score     | ~0.71   |
| ROC-AUC      | ~0.80   |

✅ Optimized for **high recall**, minimizing false negatives in a medical context.

---

## 🛠️ Tech Stack

- Python 3.x
- Pandas, NumPy, Seaborn, Matplotlib
- Scikit-learn (Pipeline, CV, Metrics)
- XGBoost

---

## 🚀 Setup Instructions

```bash
# Clone the repo
C

# Install required packages
pip install -r requirements.txt

# Run the main script
python cardio_xgboost_analysis.py