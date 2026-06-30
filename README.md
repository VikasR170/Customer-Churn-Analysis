# 📊 Customer Churn Analysis

## 📌 Project Overview

Customer churn is one of the biggest challenges for subscription-based businesses. This project analyzes customer behavior to identify the factors that contribute to churn and highlights customer segments that are at the highest risk of leaving.

Using Exploratory Data Analysis (EDA), the project uncovers meaningful patterns related to customer contracts, payment methods, tenure, internet services, and demographic characteristics to support data-driven retention strategies.


## 🎯 Objectives

- Analyze customer churn patterns.
- Identify the major factors influencing churn.
- Discover high-risk customer segments.
- Provide actionable business recommendations to improve customer retention.

## 📂 Dataset

The dataset contains **7,043 customer records** with **21 features**, including:

- Customer ID
- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Multiple Lines
- Internet Service
- Online Security
- Online Backup
- Device Protection
- Tech Support
- Streaming TV
- Streaming Movies
- Contract Type
- Paperless Billing
- Payment Method
- Monthly Charges
- Total Charges
- Churn (Target Variable)

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab


## 📈 Project Workflow

### 1. Data Loading
- Imported customer churn dataset.
- Inspected dataset structure and data types.

### 2. Data Cleaning
- Replaced blank values in `TotalCharges`.
- Converted data type to float.
- Checked for missing values.
- Verified duplicate customer IDs.
- Converted `SeniorCitizen` values from 0/1 to Yes/No.

### 3. Exploratory Data Analysis (EDA)

Visualizations performed:

- Customer Churn Distribution
- Churn Percentage (Pie Chart)
- Gender vs Churn
- Senior Citizen Analysis
- Tenure Distribution
- Contract Type vs Churn
- Internet Service Analysis
- Additional Service Analysis
- Payment Method vs Churn


## 🔍 Key Insights

### 📅 Contract Type
Customers with **Month-to-Month contracts** have the highest churn rate, while customers with One-Year and Two-Year contracts are more likely to stay.

### 💳 Payment Method
Customers using **Electronic Check** as their payment method are significantly more likely to churn.

### ⏳ Customer Tenure
New customers (especially within the first few months) show the highest likelihood of leaving, whereas long-term customers tend to remain loyal.

### 🌐 Internet Service
Customers using **Fiber Optic Internet** exhibit a higher churn rate compared to DSL users.

### 👴 Senior Citizens
Senior citizens have a relatively higher churn percentage than non-senior customers.

### 🛡️ Additional Services
Customers without:
- Online Security
- Tech Support
- Device Protection
- Online Backup

are more likely to cancel their subscriptions.



## 📊 Business Recommendations

- Encourage customers to switch to longer-term contracts.
- Promote automatic payment methods instead of electronic checks.
- Improve onboarding and engagement during the first few months.
- Enhance Fiber Optic service quality and customer support.
- Offer loyalty rewards for long-term customers.
- Provide personalized support and retention programs for senior citizens.
- Bundle security and technical support services to improve customer satisfaction.
  

## 📈 Outcome

The analysis successfully identified the major drivers of customer churn and the customer segments most at risk.

By implementing the recommended retention strategies, businesses can:

- Reduce customer churn
- Increase customer satisfaction
- Improve customer lifetime value
- Strengthen long-term customer loyalty


## 📷 Sample Visualizations

- Customer Churn Count
- Churn Percentage Pie Chart
- Gender vs Churn
- Senior Citizen vs Churn
- Tenure Distribution
- Contract Type Analysis
- Internet Service Analysis
- Payment Method Analysis


## 👨‍💻 Author

**Vikas Rajbhar**

Customer Churn Analysis using Python | Exploratory Data Analysis (EDA)

---

## ⭐ If you found this project useful, don't forget to star the repository!
