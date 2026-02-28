# Churn-prediction
This project builds a Logistic Regression model to predict customer churn using the Churn BigML dataset.  The goal is to classify whether a customer will churn (leave the service) or not based on usage patterns and account information.
#Problem Statement
Customer churn is a major challenge for subscription-based businesses.
By predicting churn early, companies can:
Identify at-risk customers
Improve retention strategies
Reduce revenue loss
This project applies supervised machine learning to solve that classification problem.

#Technologies Used
Python
Pandas
NumPy
Matplotlib
Scikit-learn

📊 Dataset
Dataset: churn-bigml-80.csv
Target variable: Churn
1 → Customer churned
0 → Customer stayed

# Model Evaluation
The model was evaluated using:
Accuracy,precision,recall,roc curve ,auc score

# Model Interpretation
To interpret feature impact:
Extracted model coefficients
Converted coefficients to Odds Ratios
Identified top factors influencing churn
#Odds ratio interpretation:
1 → Increases likelihood of churn
< 1 → Decreases likelihood of churn
This allows business-level insight beyond just prediction.

# How to Run
Clone the repository
Install dependencies:
pip install pandas numpy matplotlib scikit-learn
Place churn-bigml-80.csv in the project directory
Run:
python task_2_1.py

#Key  Learning Outcomes
Handling categorical data
Feature scaling
Logistic Regression for classification
ROC curve analysis
Model interpretability using odds ratios

