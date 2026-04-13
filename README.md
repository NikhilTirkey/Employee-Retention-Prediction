# 🧑‍💼 Employee Retention Prediction

> Predicting job change likelihood for data science course enrollees using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![ML](https://img.shields.io/badge/ML-Classification-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project predicts whether a data science course enrollee is likely to 
look for a new job (target = 1) or stay with their current employer (target = 0).

Built as a Capstone Project for **Boston Institute of Analytics**.

---

## 📂 Dataset

| File | Description |
|------|-------------|
| `Data/aug_train.csv` | 19,158 training records |
| `Data/aug_test.csv` | 2,129 test records |

**Features:** city, city_development_index, gender, relevent_experience,
enrolled_university, education_level, major_discipline, experience,
company_size, company_type, last_new_job, training_hours

**Target:** 0 = Not looking for job change, 1 = Looking for job change

---

## 🔍 Project Steps

### 1. Exploratory Data Analysis
- Analyzed missing values (company_type: 32%, company_size: 31%)
- Found class imbalance: 75% Class 0 vs 25% Class 1
- City development index had strongest correlation (-0.34) with target

### 2. Data Preprocessing
- Filled missing values using **Mode imputation**
- Created new features: `city_tier` and `training_bucket`
- Applied **Label Encoding** for categorical variables
- Applied **StandardScaler** for numerical variables
- Used **SMOTE** to handle class imbalance

### 3. Models Evaluated

| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| Logistic Regression | 68.40% | 0.7347 |
| Random Forest ⭐ | **82.11%** | **0.8945** |
| XGBoost | 80.72% | 0.8804 |
| LightGBM | 81.30% | 0.8889 |

### 4. Best Model
**Random Forest** with ROC-AUC = **0.8945**

### 5. Top Features
1. city_development_index (0.254)
2. training_hours (0.218)
3. experience (0.134)

---

## 📊 Visualizations

| Plot | Description |
|------|-------------|
| ![EDA](eda_part1.png) | Target distribution, training hours, CDI |
| ![Categorical](eda_part2.png) | Categorical features vs target |
| ![Heatmap](eda_correlation.png) | Feature correlation heatmap |
| ![CM](confusion_matrices.png) | Confusion matrices for all models |
| ![ROC](roc_curves.png) | ROC curves comparison |
| ![FI](feature_importance.png) | Feature importance - Random Forest |

---

## 🛠️ Libraries Used

```python
pandas, numpy, matplotlib, seaborn
scikit-learn, xgboost, lightgbm
imbalanced-learn (SMOTE)
```

---

## 📁 Project Structure
├── Data/
│   ├── aug_train.csv
│   └── aug_test.csv
├── Employee_Retention_Prediction.ipynb   # Main notebook
├── submission.csv                         # Final predictions
├── eda_part1.png                          # EDA visualizations
├── eda_part2.png
├── eda_correlation.png
├── confusion_matrices.png
├── roc_curves.png
├── feature_importance.png
├── Employee_Retention_Prediction_Report.docx
└── Employee_Retention_Prediction_Final.pptx

---

## ▶️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/Employee-Retention-Prediction.git
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm imbalanced-learn
```

3. Open the notebook:
```bash
jupyter notebook Employee_Retention_Prediction.ipynb
```

4. Run all cells from top to bottom

---

## 📈 Results

- **Best Model:** Random Forest
- **Accuracy:** 82.11%
- **ROC-AUC:** 0.8945
- **Predicted Job Seekers (test set):** 606 out of 2,129 (28.5%)

---

## 👨‍🎓 About

**Capstone Project — Boston Institute of Analytics**  
April 2026
