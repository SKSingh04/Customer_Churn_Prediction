# Customer Churn Prediction

A Machine Learning project that predicts whether a customer is likely to churn based on demographic and subscription-related features. This project compares multiple classification algorithms and evaluates their performance to identify the best predictive model.

---

## Project Overview

Customer churn is one of the biggest challenges for subscription-based businesses. Predicting churn allows companies to proactively retain customers through targeted marketing and customer support strategies.

This project uses multiple machine learning models to classify customers as either:

- **0 → No Churn**
- **1 → Churn**

The models are trained and evaluated using customer demographics, spending patterns, subscription information, and support interactions.

---

## Dataset

The dataset contains **1,000 customer records** with the following features:

| Feature | Description |
|---------|-------------|
| Customer_ID | Unique customer identifier |
| Age | Customer age |
| Gender | Gender (0 = Male, 1 = Female) |
| Monthly_Spending | Monthly spending amount |
| Subscription_Length | Subscription duration |
| Support_Interactions | Number of customer support interactions |
| Churn | Target variable (0 = No Churn, 1 = Churn) |

### Dataset Summary

- Total Records: **1000**
- Features Used: **5**
- Target Variable: **Churn**
- Churn Rate: **24.2%**
- Missing Values: **None**

---

# Project Workflow

## 1. Data Loading

- Load dataset using Pandas
- Explore dataset structure
- Check data types
- Verify missing values
- Analyze target distribution

---

## 2. Exploratory Data Analysis (EDA)

The following visualizations were created:

- Feature distributions
- Customer age distribution
- Monthly spending distribution
- Subscription length distribution
- Support interaction distribution
- Gender distribution
- Churn distribution
- Churn rate by gender
- Churn rate by subscription length
- Correlation heatmap

---

## 3. Data Preprocessing

- Removed `Customer_ID`
- Split features and target
- Train-test split (80:20)
- Standardized features for Logistic Regression

---

## 4. Machine Learning Models

The following models were implemented:

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier
- XGBoost Classifier

---

## 5. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report
- ROC Curve

---

# Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|-------|----------|-----------|--------|----------|----------|
| Logistic Regression | 0.7600 | 0.0000 | 0.0000 | 0.0000 | 0.5252 |
| Random Forest | 0.7600 | 0.5000 | 0.0417 | 0.0769 | 0.6027 |
| Gradient Boosting | 0.7300 | 0.3333 | 0.1250 | **0.1818** | 0.5791 |
| XGBoost | 0.7300 | 0.2500 | 0.0625 | 0.1000 | 0.5714 |

---

# Best Model

**Gradient Boosting Classifier**

**Performance**

- Accuracy: **73.0%**
- Precision: **33.33%**
- Recall: **12.50%**
- F1-Score: **18.18%**
- ROC-AUC: **57.91%**

Although the overall accuracy is reasonable, the low recall and F1-score indicate that the dataset is imbalanced and the model struggles to correctly identify churned customers.

---

# Feature Importance

According to the Gradient Boosting model:

| Feature | Importance |
|----------|------------|
| Monthly Spending | 0.4756 |
| Age | 0.2659 |
| Subscription Length | 0.1338 |
| Support Interactions | 0.0862 |
| Gender | 0.0384 |

**Most influential feature:** Monthly Spending

---

# Project Structure

```
Customer-Churn-Prediction/
│
├── customer_churn_dataset.csv
├── Customer_Churn_Prediction.ipynb
├── README.md
└── requirements.txt
```

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- XGBoost

---

# Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Customer-Churn-Prediction.git
```

Navigate into the project

```bash
cd Customer-Churn-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

# Requirements

```
pandas
numpy
matplotlib
seaborn
plotly
scikit-learn
xgboost
```

Install manually:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn xgboost
```

---

# Results

- Successfully built and compared four machine learning models.
- Gradient Boosting achieved the highest F1-score among the tested models.
- Monthly Spending was identified as the strongest predictor of customer churn.
- The dataset is imbalanced (24.2% churn), which affected the models' ability to detect churned customers.

---

# Future Improvements

- Handle class imbalance using SMOTE or class weights.
- Perform hyperparameter tuning with GridSearchCV.
- Add cross-validation.
- Engineer additional features.
- Experiment with LightGBM and CatBoost.
- Deploy the model using Flask, FastAPI, or Streamlit.

---

# Author

**Suraj Singh**

GitHub: https://github.com/SKSingh04

LinkedIn: https://linkedin.com/in/suraj-singh-49089b384
