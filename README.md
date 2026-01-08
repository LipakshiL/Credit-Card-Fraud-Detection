Project Overview

This project focuses on detecting fraudulent credit card transactions using machine learning.
The objective is to build a classification model that can distinguish between legitimate and fraudulent transactions based on historical transaction data.

The project covers data exploration, preprocessing, model training, and evaluation using accuracy as the primary metric.
Dataset

Source: Kaggle – Credit Card Fraud Detection (MLG-ULB)

Total Transactions: 284,807

Fraudulent Transactions: 492

Features:

V1–V28: PCA-transformed features (to protect sensitive information)

Time: Time elapsed since the first transaction

Amount: Transaction amount

Target Variable:

Class

0 → Non-Fraud

1 → Fraud
Project Objectives

Perform exploratory data analysis (EDA)

Understand patterns between fraud and non-fraud transactions

Preprocess the dataset for modeling

Build a baseline machine learning model

Evaluate model performance using accuracy
Technologies Used

Python

Jupyter Notebook

Libraries:

pandas

numpy

matplotlib

seaborn

scikit-learn
Exploratory Data Analysis

Key observations from EDA:

The dataset is highly imbalanced, with very few fraud cases

Transaction amount and time show different distributions for fraud and non-fraud

PCA-transformed features display variation between classes
Exploratory Data Analysis

Key observations from EDA:

The dataset is highly imbalanced, with very few fraud cases

Transaction amount and time show different distributions for fraud and non-fraud

PCA-transformed features display variation between classes
Results & Conclusion

The Logistic Regression model was successfully trained and evaluated

The model achieved high accuracy on the test data

The project demonstrates a complete machine learning workflow including data loading, EDA, preprocessing, modeling, and evaluation
