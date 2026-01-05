# H1N1 Vaccination Prediction using Machine Learning

## Project Overview
This project focuses on predicting whether an individual is likely to take the **H1N1 influenza vaccine** based on demographic information, health opinions, and behavioral factors.  
The problem is framed as a **binary classification task**, where the target variable indicates vaccination uptake (Yes / No).

This project demonstrates a complete **end-to-end machine learning workflow**, from data preprocessing to model evaluation.

---

## Problem Statement
Public health authorities need to identify individuals who are less likely to take vaccines in order to improve awareness and intervention strategies.

**Objective:**  
Build a machine learning model that can accurately predict H1N1 vaccination uptake using survey-based features.

---

## Dataset Description
The dataset contains survey responses related to:
- Demographics (age, education, income, race)
- Health behavior and opinions
- Vaccine-related knowledge and risk perception

### Files used:
- `training_set_features.csv`
- `training_set_labels.csv`
- `test_set_features.csv`

> Note: Dataset files are not uploaded to GitHub to keep the repository clean.

---

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib / Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Exploration (EDA)
- Analysis of binary, ordinal, and categorical features
- Understanding class distribution
- Identifying missing values

### 2. Data Preprocessing
- Handling missing values
- Encoding categorical variables
- Processing ordinal features
- Feature scaling (where required)
- Train–test data preparation

### 3. Model Building
Multiple machine learning models were trained and evaluated:
- Logistic Regression
- Random Forest Classifier

### 4. Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score

Special attention was given to **recall**, as identifying individuals unlikely to vaccinate is critical in public health scenarios.

---

## Results & Insights
- Tree-based models performed better in capturing non-linear relationships.
- Logistic Regression provided strong interpretability.
- Random Forest achieved better overall performance.
- The final model balances predictive performance with real-world applicability.

---

## Key Learnings
- Importance of proper feature encoding
- Handling imbalanced and opinion-based data
- Model selection based on business impact, not just accuracy
- End-to-end ML project structuring

---

## Future Improvements
- Hyperparameter tuning
- Advanced ensemble methods
- Feature importance analysis
- Deployment using Streamlit or Flask

---

## Author
**Sudharshan**  
Machine Learning Enthusiast  
