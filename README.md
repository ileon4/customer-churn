# 🏦 Customer Churn Prediction Engine

An end-to-end machine learning classification project that predicts which Beta Bank customers are likely to leave. Multiple classification models and class-balancing techniques were evaluated to help the bank identify at-risk customers and prioritize retention efforts.

---

## Project at a Glance

**Business Goal:** Identify customers who are likely to leave Beta Bank

**Best Model:** CatBoost Classifier

**Test F1 Score:** 64.71%

**Target F1 Score:** 59%

**Primary Tools:** Python, pandas, scikit-learn

**Business Outcome:** Developed a churn-detection model that exceeded the required F1 threshold and identified 71% of customers who ultimately churned.

---

## Business Problem

Beta Bank has experienced a gradual loss of customers. Because retaining an existing customer is generally less expensive than acquiring a replacement, the bank needs a way to identify customers who are at risk of leaving.

The objective of this project was to build a classification model that predicts whether a customer will terminate their relationship with the bank.

Because only 20.4% of the customers in the dataset had churned, the project also required addressing substantial class imbalance.

---

## Solution Overview

This project includes:

- Exploratory data analysis
- Missing-value treatment
- Categorical feature encoding
- Numerical feature scaling
- Training and validation data preparation
- Class-imbalance analysis
- Upsampling and downsampling
- Class-weight adjustment
- Logistic Regression, Random Forest, and CatBoost comparison
- Hyperparameter optimization
- Final model evaluation

---

## Models Evaluated

| Model | Purpose | Evaluation |
|---|---|---|
| Logistic Regression | Interpretable baseline classifier | Used to establish baseline performance |
| Random Forest | Nonlinear ensemble classifier | Strong baseline: Test F1 = 0.6410, ROC-AUC = 0.8736 |
| CatBoost | Gradient boosting for tabular data | Best overall model: Test F1 = 0.6471, ROC-AUC = 0.8763 |

---

## Business Recommendation

The tuned CatBoost classifier was selected as the final model.

It achieved an F1 score of 64.71%, exceeding the project's required threshold of 59%. The model correctly identified 287 of the 407 customers who churned, resulting in 71% recall.

Beta Bank could use the model to rank customers by churn risk and direct retention offers toward those most likely to leave.

The prediction should support—not replace—business judgment. Retention campaigns should also consider customer value, intervention cost, and the probability that an offer will prevent churn.

---

## Business Impact

The model could help Beta Bank:

- Detect customers at risk of leaving
- Prioritize retention outreach
- Reduce missed churn cases
- Allocate retention resources more efficiently
- Support data-informed customer-management decisions

---

## Results

### Final Model Performance

| Metric | Value |
|---|---:|
| F1 Score | 64.71% |
| Accuracy | 84% |
| Precision | 60% |
| Recall | 71% |
| ROC-AUC | 0.8763 |
| Threshold | 0.5852 |
| Correctly Identified Churn Cases | 287 of 407 |
| False Negatives | 120 |

---

## Class Imbalance

The target variable was substantially imbalanced:

| Customer Outcome | Share |
|---|---:|
| Remained with the bank | 79.6% |
| Churned | 20.4% |

Several approaches were evaluated to improve minority-class detection:

- Class weighting
- Upsampling
- Downsampling
- Threshold and model comparison

F1 score was used as the primary model-selection metric because accuracy alone can conceal poor churn detection in an imbalanced dataset.

---

## Technical Highlights

- Compared Logistic Regression, Random Forest, and CatBoost classifiers
- Tested 20 hyperparameter combinations
- Evaluated four approaches to class imbalance
- Exceeded the required 59% F1 target
- Achieved a test F1 score of 64.71%
- Reached 71% recall for churned customers
- Correctly detected 287 of 407 churn cases
- Reduced false negatives to 120 on the final test set

---

## Repository Structure

```text
customer-churn/
├── README.md
├── requirements.txt
├── data/
│   └── raw/
│       └── churndata.csv
├── images/
└── notebooks/
	├── Customer Churn.ipynb
	└── catboost_info/
		├── catboost_training.json
		├── learn_error.tsv
		├── test_error.tsv
		├── time_left.tsv
		├── learn/
		├── test/
		└── tmp/
```