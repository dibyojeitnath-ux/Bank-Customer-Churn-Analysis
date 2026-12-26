# Bank Customer Churn Analysis & Prediction

## Project Overview

Customer churn is a major challenge for banking institutions, as losing existing customers can affect revenue, customer relationships and long-term business growth.

This project focuses on analysing customer behaviour, identifying factors associated with customer churn and developing machine learning models to predict customers who are likely to leave the bank.

The objective is to generate actionable business insights that can help financial institutions improve customer retention strategies.

## Business Objectives

- Analyse customer churn patterns and behaviour.
- Identify important factors associated with customer attrition.
- Perform Exploratory Data Analysis (EDA).
- Apply statistical hypothesis testing.
- Develop and evaluate machine learning classification models.
- Interpret model predictions using SHAP.
- Provide data-driven business recommendations.

## Dataset Overview

The dataset contains 10,000 customer records with information about demographics, banking relationships, account activity and customer satisfaction.

**Target Variable:** `Exited`

- 0 – Customer retained
- 1 – Customer churned

**Dataset distribution:**
- Retained customers: 7,962
- Churned customers: 2,038
- Overall churn rate: 20.38%

## Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## Project Methodology

### 1. Data Cleaning and Preprocessing
- Checked missing values and duplicate records.
- Removed irrelevant identifiers.
- Handled categorical and numerical features.
- Applied One-Hot Encoding and Standard Scaling where appropriate.
- Split the dataset into training, validation and test subsets.

### 2. Exploratory Data Analysis
Analysed customer churn across:
- Age groups
- Geography
- Gender
- Number of banking products
- Account balance
- Customer activity status
- Customer complaints

### 3. Statistical Analysis

Applied statistical techniques to investigate relationships between customer characteristics and churn:

- Chi-square test of independence
- Mann–Whitney U test
- Cramér's V
- Rank-biserial correlation

### 4. Machine Learning Models

Developed and evaluated the following classification algorithms:

- Logistic Regression
- Random Forest
- Gradient Boosting
- XGBoost

Evaluated model performance using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Precision-Recall Curve

Hyperparameter tuning was conducted during model development. Previously selected parameters were used to refit the tuned models in the final notebook.

### 5. Model Explainability

Used SHAP (SHapley Additive exPlanations) to understand how individual features influence model predictions.

Important predictive features included:
- Age
- Number of Products
- IsActiveMember
- Geography (Germany)

## Key Business Findings

- Customers aged 50–59 recorded the highest churn rate of approximately 56.04%.
- Inactive customers had a higher churn rate (26.87%) than active customers (14.27%).
- Germany recorded the highest geographical churn rate at approximately 32.44%.
- Customers holding two products had a substantially lower churn rate (7.60%) than customers holding one product (27.71%).
- Customer complaints showed an exceptionally strong association with churn.
- Age, product ownership and customer activity were among the important predictors identified through model explainability.

## Model Evaluation

The original XGBoost model achieved an F1-score of approximately 59.93% at the default threshold of 0.50.

Threshold analysis showed that the original XGBoost model achieved its highest observed F1-score of approximately 62.00% at a threshold of 0.40.

The tuned XGBoost model achieved an F1-score of approximately 60.04% at the default threshold of 0.50.

The original XGBoost model also achieved an Average Precision score of approximately 0.692, compared with 0.677 for tuned XGBoost.

These findings demonstrate that model performance depends on the evaluation metric and classification threshold.

## Business Recommendations

- Introduce targeted retention programmes for customers aged 40–59.
- Improve engagement with inactive customers.
- Investigate customer experience and service quality in Germany.
- Study product combinations and customer needs before designing cross-selling strategies.
- Strengthen complaint resolution and customer follow-up processes.
- Use predictive churn scores to prioritise proactive retention campaigns.

## Limitations

- The analysis identifies associations and predictive patterns, not causal relationships.
- The complaint variable was excluded from predictive modelling because its timing may introduce target leakage.
- Some customer segments, particularly those holding three or four products, have relatively small sample sizes.
- The test dataset was explored during earlier model and threshold analysis; therefore, its results should not be considered a completely untouched final evaluation.
- Model performance should be validated on new customer data before any production deployment.

## Conclusion

This project demonstrates how exploratory data analysis, statistical testing and machine learning can be combined to understand customer churn in the banking sector.

By identifying customer segments associated with higher churn risk and explaining important model predictions, the analysis provides insights that can support more targeted customer-retention strategies.

The project highlights the practical application of Python and machine learning in solving a real-world business analytics problem.

---

**Project Category:** Banking Analytics | Customer Churn Prediction | Machine Learning
