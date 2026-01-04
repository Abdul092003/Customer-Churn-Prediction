#  Customer Churn Prediction (Bank Customers)
##  Overview

Customer churn is a critical problem in the banking industry, as retaining existing customers is more cost-effective than acquiring new ones.
This project uses machine learning to predict whether a bank customer is likely to leave the bank based on their demographic, financial, and behavioral data.

#  Project Objectives

Predict customer churn using supervised machine learning

Analyze customer behavior patterns

Identify key factors influencing churn

Support data-driven customer retention strategies

#  Dataset

Churn Modelling Dataset

Contains data for 10,000 bank customers

Includes demographic, financial, and activity-based features

Target Variable

Exited

1 → Customer left the bank

0 → Customer stayed

#  Features Used

CreditScore

Geography

Gender

Age

Tenure

Balance

NumOfProducts

HasCrCard

IsActiveMember

EstimatedSalary

#  Tech Stack

Python

Jupyter Notebook

Pandas & NumPy

Matplotlib & Seaborn

Scikit-learn

#  Project Workflow

Problem Understanding

Defined business objective and ML approach

Data Preprocessing

Removed irrelevant columns

Checked for missing values

Encoded categorical variables:

Gender → Label Encoding

Geography → One-Hot Encoding

Exploratory Data Analysis (EDA)

Churn distribution analysis

Feature-wise churn comparison

Correlation analysis

Model Building

Train-test split (80/20)

Trained a Random Forest Classifier

Model Evaluation

Accuracy score

Confusion matrix

Precision, Recall, F1-Score

Feature Importance

Identified the most influential features affecting churn

#  Model Used
Random Forest Classifier

Ensemble learning method using multiple decision trees

Reduces overfitting

Provides feature importance for interpretability

#  Evaluation Metrics

Accuracy

Confusion Matrix

Precision

Recall

F1-Score

#  Key Insights

Inactive customers show a higher likelihood of churn

Account balance and age significantly affect churn behavior

Customers using fewer products are more likely to leave

#  Conclusion

The model successfully predicts customer churn and provides valuable insights into customer behavior. These insights can help banks design targeted retention strategies and improve customer satisfaction.

#  Future Enhancements

Compare multiple models (Logistic Regression, XGBoost)

Address class imbalance using SMOTE

Hyperparameter tuning

Deploy the model using Streamlit or Flask

#  Repository Structure
├── Customer_Churn_Prediction.ipynb

├── Churn_Modelling.csv

├── README.md
