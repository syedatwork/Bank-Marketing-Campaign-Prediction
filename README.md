# Portuguese Bank Marketing Campaign Prediction

## Overview

This project focuses on predicting whether a customer will subscribe to a term deposit based on data collected from direct marketing campaigns conducted by a Portuguese banking institution.

The goal is to help the bank's marketing team identify potential customers who are more likely to purchase the product, enabling more targeted and efficient marketing strategies.

---

## Problem Statement

The project addresses the following objectives:

- Perform Exploratory Data Analysis (EDA) on the banking dataset.
- Build predictive machine learning models to identify potential subscribers.
- Compare multiple models and select the best-performing model.
- Provide business recommendations to improve marketing campaign effectiveness.

---

## Dataset

The dataset contains information from direct phone-call marketing campaigns conducted by a Portuguese bank between 2008 and 2010.

### Dataset Information
- Records: 41,188 customers
- Features: 20 input variables
- Target Variable: `y`
  - `yes` → Customer subscribed to a term deposit
  - `no` → Customer did not subscribe

### Key Features

- Age
- Job
- Marital Status
- Education
- Housing Loan
- Personal Loan
- Contact Type
- Campaign Contacts
- Previous Campaign Outcome
- Consumer Confidence Index
- Employment Variation Rate
- Euribor Rate

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Machine Learning Algorithms

---

## Project Workflow

### 1. Data Understanding
- Dataset Exploration
- Feature Analysis
- Missing Value Detection

### 2. Exploratory Data Analysis
- Univariate Analysis
- Bivariate Analysis
- Correlation Analysis
- Customer Behavior Insights

### 3. Data Preprocessing
- Handling Missing Values
- Encoding Categorical Variables
- Feature Scaling
- Data Cleaning

### 4. Model Building
Multiple classification models were trained and evaluated to predict customer subscription behavior.

Possible models include:
- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

## Model Performance

Several machine learning classification models were trained and evaluated to predict whether a customer would subscribe to a term deposit.

| Model | Accuracy |
|---------|---------|
| Gradient Boosting | **91.88%** |
| Random Forest | **91.81%** |
| Logistic Regression | **90.64%** |
| KNN | **89.65%** |
| SVM | **89.65%** |
| Decision Tree | **89.35%** |
| Naive Bayes | **87.25%** |

### Best Model

🏆 **Gradient Boosting** achieved the highest accuracy of **91.88%**, making it the best-performing model for this project.

### 5. Model Evaluation
Models were compared using:
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

---

## Business Impact

The predictive model can help the bank:

- Reduce marketing costs.
- Improve campaign conversion rates.
- Identify high-potential customers.
- Optimize customer targeting strategies.
- Increase term deposit subscriptions.

---

## Project Structure

```text
├── Portuges_Bank Project.ipynb
├── bank-additional-full.csv
├── PRCP-1000-Portuges_Bank.docx
├── README.md
```

---

## Future Improvements

- Hyperparameter tuning
- Feature selection techniques
- Model deployment using Flask/FastAPI
- Real-time prediction dashboard
- Explainable AI using SHAP

---

## Author

**Syed Abdul Wahab**

- Email: [syedatwork12@gmail.com](mailto:syedatwork12@gmail.com)
- LinkedIn: [wahab12](https://www.linkedin.com/in/wahab12)
- GitHub: [syedatwork](https://github.com/syedatwork)