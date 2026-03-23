# Credit Risk Classification for Loan Approval

## Overview

This project focuses on building a machine learning model to classify loan applicants as either low risk or high risk. The objective is to support financial institutions in making informed lending decisions by estimating the likelihood of loan default.

---

## Problem Statement

Financial institutions must evaluate the risk associated with loan applicants. Incorrect classification can lead to financial losses or missed opportunities. The goal of this project is to develop a reliable classification model and analyze the trade-offs between different types of prediction errors.

---

## Dataset

The project uses the German Credit Dataset, which contains information about loan applicants, including:

- Age
- Employment status
- Credit history
- Loan amount
- Savings
- Housing status

The target variable represents the credit risk class.

---

## Methodology

The following steps were applied:

1. Data loading and preprocessing
2. Handling categorical variables using label encoding
3. Splitting the dataset into training and testing sets
4. Feature scaling using standardization
5. Model training using multiple algorithms
6. Model evaluation using classification metrics

---

## Models Used

- Logistic Regression
- Support Vector Machine (SVM)
- Gradient Boosting Classifier

---

## Handling Class Imbalance

Class imbalance was addressed using class weighting. This approach assigns higher importance to the minority class during training, reducing the likelihood of biased predictions.

---

## Evaluation Metrics

The models were evaluated using:

- Confusion Matrix
- Precision, Recall, and F1-score
- ROC-AUC Score
- ROC Curve

Special attention was given to minimizing false positives, as incorrectly classifying high-risk applicants as low-risk can result in financial loss.

---

## Results

Gradient Boosting showed strong performance compared to other models. However, the best model depends on the evaluation criteria and the trade-off between false positives and false negatives.

---

## Ethical Considerations

- Machine learning models may introduce bias based on sensitive attributes such as age, income, or employment status.
- Incorrect predictions can lead to unfair loan decisions.
- It is important to ensure fairness, transparency, and accountability in financial decision-making systems.

---

## Conclusion

This project demonstrates how machine learning can be applied to credit risk classification. The results highlight the importance of handling class imbalance and carefully selecting evaluation metrics to align with business objectives.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---
## Data Source

The dataset used in this project is the Statlog (German Credit Data), which is publicly available on the UCI Machine Learning Repository:

https://archive-beta.ics.uci.edu/dataset/144/statlog+german+credit+data

This dataset is widely used for credit risk classification and contains information about loan applicants and their credit history.

