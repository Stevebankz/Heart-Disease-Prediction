# Heart Disease Prediction

ℹ️ This project focuses on predicting the risk of cardiovascular disease (CVD), particularly heart attacks, which account for four out of five CVD deaths according to the World Health Organization.

## Data Preparation

📊 The dataset used in this research is sourced from an ongoing cardiovascular study in Framingham, Massachusetts. The objective is to predict whether patients have a 10-year risk of future coronary heart disease (CHD). The dataset comprises over 4,000 records with 15 attributes containing patients' information.

📌 Feel free to explore further insights into the dataset to better understand the factors contributing to heart disease prediction using logistic regression.

## Results

Logistic regression on six features (age, sex, cigarettes per day, total cholesterol, systolic blood pressure, glucose), scored on a held-out 30% test set:

| Metric | Test score |
|---|---|
| ROC AUC | 0.72 |
| CHD recall (at-risk patients found) | 0.69 |
| CHD precision | 0.26 |
| Balanced accuracy | 0.66 |
| Accuracy | 0.65 |

Only about 15% of patients develop CHD, so always predicting "no CHD" would score 0.85 accuracy while finding nobody at risk. The model therefore uses balanced class weights, which trades accuracy for recall. About three in four of its warnings are false alarms, so it is a learning project, not a medical tool.
