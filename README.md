# Telecom Customer Churn Analysis & Prediction

## Project Overview
Exploratory Data Analysis (EDA) and Machine Learning classification project analyzing 7,043 customer records from the IBM Telco dataset to uncover key drivers of service cancellation and predict at-risk subscribers.

## Key Business Findings
- Overall Churn Rate: 26.54% of customers churned while 73.46% were retained.
- Contract Impact: Month-to-month subscribers showed a **42.7% churn rate**, compared to **11.3%** for one-year and **2.8%** for two-year contracts.
- Pricing Sensitivity: Churned customers had noticeably higher median monthly charges (~$80) than retained customers (~$64).

## Tools & Workflow
- Data Cleaning (`Pandas`, `NumPy`): Handled missing/blank values in `Total Charges` and removed post-churn leakage columns (`Churn Score`, `Churn Reason`, `CLTV`).
- Visualization (`Matplotlib`, `Seaborn`): Built multi-panel count and box plots comparing churn across contract types and monthly billing tiers.
- Predictive Modeling (`Scikit-Learn`): Applied one-hot encoding, `StandardScaler`, and an 80/20 stratified train-test split to train a **Logistic Regression** classifier achieving **79.99% test accuracy**.

![EDA Charts](churn_eda_charts.png)
