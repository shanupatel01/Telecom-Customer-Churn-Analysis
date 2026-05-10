# Customer Churn Prediction using Machine Learning

## Telecom Customer Retention Analysis using Python & Machine Learning

## Overview

This project focuses on predicting customer churn in the telecommunications industry using machine learning techniques. Customer churn refers to customers leaving a company and switching to competitors, which directly impacts business revenue and growth.

The project analyzes customer behavior data from an Iranian telecommunication company and applies different machine learning classifiers to identify customers likely to churn.

Special focus was given to handling imbalanced datasets using techniques such as:
- SMOTE (Synthetic Minority Oversampling Technique)
- Undersampling

The performance of multiple machine learning models was compared using various evaluation metrics.

---

## Problem Statement

Customer retention has become one of the biggest challenges in the telecom industry due to:
- Increasing competition
- Changing customer loyalty
- High customer acquisition costs

The goal of this project is to:
- Predict customer churn accurately
- Identify factors affecting customer attrition
- Help telecom companies improve customer retention strategies

---

## Objectives

- Analyze customer churn behavior
- Handle imbalanced datasets effectively
- Compare multiple machine learning classifiers
- Improve churn prediction accuracy
- Identify key churn influencing factors
- Suggest strategies to reduce customer churn

---

## Technologies Used

### Programming Language
- Python

### Libraries
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- XGBoost
- Imbalanced-learn (SMOTE)

---

## Dataset Information

The dataset was collected from an Iranian telecommunication company over a period of 12 months.

### Dataset Size
- 3150 customer records

### Dataset Features
- Customer demographics
- Service usage
- Subscription details
- Billing information
- Customer activity
- Churn status

---

## Machine Learning Techniques Used

### Data Balancing Techniques
- SMOTE
- Undersampling

### Classification Algorithms
- Random Forest
- Logistic Regression
- Naive Bayes
- Decision Tree
- Support Vector Classifier (SVC)
- XGBoost

---

## Project Workflow

```text
Raw Telecom Dataset
        ↓
Data Cleaning & Preprocessing
        ↓
Handling Imbalanced Data
(SMOTE / Undersampling)
        ↓
Feature Selection
        ↓
Machine Learning Model Training
        ↓
Performance Evaluation
        ↓
Customer Churn Prediction
