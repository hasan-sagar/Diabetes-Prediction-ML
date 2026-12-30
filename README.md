# Diabetes Risk Classification Pipeline

A machine learning project exploring demographic, clinical, and behavioral indicators associated with diabetes status. This repository contains the data preprocessing pipeline, exploratory data analysis (EDA), cross validated model comparison, and feature importance evaluation.

## Project Overview

The goal of this project is to build, evaluate, and interpret classification models using cross-validation and a held out test set to assess generalisation.

### Workflow

1. **Exploratory Data Analysis (EDA):** Inspecting distributions, missing values, and class imbalance.
2. **Preprocessing:** Scaling numerical features, encoding categorical variables, and reducing preprocessing leakage through scikit-learn pipelines.
3. **Model Selection:** Comparing KNN, Logistic Regression, and Random Forest using stratified 5-fold cross-validation optimised for positive-class F1-score.
4. **Evaluation:** Assessing the selected model on an unseen, held-out test set using precision, recall, F1-score, ROC-AUC, and average precision.
5. **Interpretability:** Calculating permutation feature importance to understand which inputs the model relies on for predictions.
