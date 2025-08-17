#  Telco Customer Churn Prediction – SMOTE vs No-SMOTE Comparison

##  Project Overview
Customer churn is a critical business challenge for telecom companies. This project aims to **predict customer churn** using various Machine Learning models and compare their performance **with and without SMOTE** (Synthetic Minority Oversampling Technique) to address class imbalance.

We evaluate **8 classification models** and track how oversampling impacts their performance in predicting churn.

---

##  Dataset
The dataset contains customer demographics, account information, and service details.

**Target variable:**
- `Churn` → `1` (Customer left) or `0` (Customer stayed)

**Example features:**
- Demographics: Gender, SeniorCitizen, Partner, Dependents
- Account: Tenure, MonthlyCharges, TotalCharges
- Services: InternetService, OnlineSecurity, TechSupport
- Contract and Payment: Contract, PaymentMethod

---

##  Approach

###  Data Preprocessing
- Missing value handling
- Encoding categorical features
- Scaling numerical features using **StandardScaler**

###  Train-Test Split
- 80% training, 20% testing

###  Handling Class Imbalance
- **Without SMOTE:** Models trained on original data
- **With SMOTE:** Oversampled minority class in training set

###  Models Used
- Logistic Regression  
- Random Forest  
- K-Nearest Neighbors (KNN)  
- Decision Tree  
- Support Vector Machine (SVM)  
- XGBoost  
- Gradient Boosting  
- Naive Bayes  

###  Evaluation Metrics
For each model and sampling method:
- Accuracy
- Precision (Churn = 1)
- Recall (Churn = 1)
- F1-score (Churn = 1)
- AUC (Area Under ROC Curve)

###  ROC Curve Analysis
- Individual ROC plots per model
- SMOTE vs No-SMOTE lines for visual comparison

---

##  Results Summary

A summary table is generated showing **Accuracy**, **Precision (Churn)**, **Recall (Churn)**, **F1-score (Churn)**, and **AUC** for all models.

Example structure:

| Model              | Accuracy (SMOTE) | Accuracy (No SMOTE) | Precision (SMOTE) | Precision (No SMOTE) | Recall (SMOTE) | Recall (No SMOTE) | F1-score (SMOTE) | F1-score (No SMOTE) | AUC (SMOTE) | AUC (No SMOTE) |
|--------------------|------------------|---------------------|-------------------|----------------------|----------------|-------------------|------------------|---------------------|-------------|----------------|
| Logistic Regression| 0.8100           | 0.8400              | 0.75              | 0.79                 | 0.83           | 0.81              | 0.79             | 0.80                | 0.81        | 0.84           |
| Random Forest      | 0.8000           | 0.8200              | 0.77              | 0.80                 | 0.80           | 0.78              | 0.78             | 0.79                | 0.80        | 0.82           |
| ...                | ...              | ...                 | ...               | ...                  | ...            | ...               | ...              | ...                 | ...         | ...            |


