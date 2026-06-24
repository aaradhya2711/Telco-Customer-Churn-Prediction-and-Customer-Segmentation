# 📊 Telco Customer Churn Prediction and Customer Segmentation

## Project Overview

Customer churn is one of the major challenges faced by telecom companies, as losing existing customers directly affects revenue and long-term growth. The goal of this project is to analyze customer behavior, identify factors associated with churn, and build a predictive model that can help businesses proactively retain at-risk customers.

In addition to churn prediction, customer segmentation was performed to group customers based on their spending patterns, tenure, and churn probability. These segments can be used to design targeted retention and marketing strategies.

---

## Dataset

The project uses the Telco Customer Churn Dataset, which contains information about customer demographics, service subscriptions, billing details, contract information, and churn status.

Key attributes used in the analysis include:

* Tenure Months
* Monthly Charges
* Total Charges
* Contract Type
* Internet Service
* Payment Method
* Technical Support
* Customer Lifetime Value (CLTV)
* Churn Status

---

## Project Objectives

* Understand customer churn patterns through exploratory data analysis.
* Identify the key factors influencing customer attrition.
* Build a machine learning model capable of predicting customer churn.
* Improve model performance through tuning and validation techniques.
* Segment customers into meaningful groups using clustering techniques.
* Generate business insights that can support customer retention initiatives.

---

## Tools and Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* OpenPyXL

---

## Exploratory Data Analysis

A detailed exploratory analysis was performed to understand customer behavior and identify patterns associated with churn.

### Numerical Features Analyzed

* Tenure Months
* Monthly Charges
* Total Charges

### Categorical Features Analyzed

* Contract Type
* Internet Service
* Payment Method
* Technical Support

### Visualizations Created

* Distribution Plots
* Box Plots
* Count Plots
* Correlation Analysis

The analysis revealed noticeable differences between churned and retained customers, particularly in terms of contract type, monthly charges, tenure, and support services.

---

## Data Preprocessing

Before model training, the dataset was prepared using the following steps:

* Converted Total Charges into numeric format.
* Handled missing values.
* Removed irrelevant and non-predictive columns.
* Applied One-Hot Encoding to categorical variables.
* Split the data into training and testing sets.

---

## Churn Prediction Model

A Random Forest Classifier was used to predict customer churn.

### Model Development

* Train-Test Split
* Random Forest Classification
* Handling Class Imbalance using class_weight='balanced'

---

## Model Evaluation

Model performance was assessed using:

* Accuracy Score
* Precision Score
* Recall Score
* F1 Score
* Confusion Matrix
* Classification Report

To ensure robustness, 5-Fold Cross Validation was also performed.

---

## Hyperparameter Tuning

Multiple combinations of:

* Number of Trees (n_estimators)
* Maximum Tree Depth (max_depth)

were evaluated to improve model performance.

### Final Model Configuration

* n_estimators = 300
* max_depth = 10
* class_weight = balanced

---

## Feature Importance Analysis

Feature importance scores were extracted from the trained Random Forest model to understand which variables contributed the most to churn prediction.

Low-impact features were removed and the model was retrained to evaluate their effect on performance.

---

## ROC-AUC Analysis

The predictive capability of the model was further evaluated using:

* ROC Curve
* Area Under Curve (AUC)

This helped assess the model's ability to distinguish between churned and non-churned customers.

---

## Customer Segmentation

After generating churn probabilities, K-Means Clustering was applied to segment customers into meaningful groups.

### Features Used for Segmentation

* Tenure Months
* Monthly Charges
* Total Charges
* Predicted Churn Probability

### Segmentation Process

* Feature Scaling using StandardScaler
* Optimal Cluster Selection using the Elbow Method
* Customer Grouping using K-Means Clustering

---

## Customer Segments

### Budget Loyal Customers

Customers with relatively low spending and low churn probability who have maintained a stable relationship with the company.

### High Risk New Customers

Customers with shorter tenure and a higher likelihood of churn who may require immediate retention efforts.

### Loyal Premium Customers

High-value customers with strong revenue contribution and long-term engagement.

---

## Key Business Insights

* Month-to-month contract customers exhibit significantly higher churn rates.
* Customers with higher monthly charges tend to be more likely to churn.
* Availability of technical support is associated with better customer retention.
* Long-tenure customers demonstrate stronger loyalty.
* Customer segmentation can help businesses prioritize retention campaigns and personalize customer engagement strategies.

---

## Future Improvements

* Implement advanced boosting algorithms such as XGBoost and LightGBM.
* Deploy the solution using Streamlit.
* Develop an interactive business dashboard.
* Integrate real-time churn prediction capabilities.
