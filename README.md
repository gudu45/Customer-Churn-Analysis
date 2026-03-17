# Customer-Churn-Analysis

# 📊 Customer Churn Analysis & Prediction

## Overview
This project performs an end-to-end customer churn analysis to identify key factors influencing customer retention. It includes data preprocessing, exploratory data analysis (EDA), feature engineering, and machine learning modeling to predict at-risk customers.

## 🎯 Business Objective
To identify critical drivers of churn and build a predictive model that helps the business improve customer retention strategies and reduce revenue loss.

## 🛠 Tools & Technologies
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (Logistic Regression, Random Forest)
- **Environment:** Jupyter Notebook

## 📁 Project Structure
- `notebooks/`: Contains the main analysis workflow.
- `src/`: Contains modular Python scripts.
- `requirements.txt`: Lists dependencies.

## 🔑 Key Findings
1. **Contract Type:** Month-to-month customers have the highest churn rate.
2. **Tenure:** Customers with less than 12 months tenure are significantly more likely to churn.
3. **Payment Method:** Electronic check payments correlate with higher churn.
4. **Monthly Charges:** Higher monthly charges increase churn probability.

## 🚀 Business Recommendations
- **Incentivize Long-Term Contracts:** Offer discounts for switching to 1-year or 2-year contracts.
- **Onboarding Program:** Implement a "First 90 Days" check-in for new customers.
- **Auto-Pay Promotion:** Encourage automatic payment methods to reduce involuntary churn.

## 📈 Model Performance
- **Model:** Random Forest Classifier
- **Accuracy:** ~85% (Simulated)
- **AUC-ROC:** ~0.85

## 🏃 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Customer-Churn-Analysis.git
