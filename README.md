# ML-fundamentals-2026

## Assignment 1: Data Preparation — Bank Marketing Dataset

**Student:** Salma Nsour

### Description

This repository contains the Jupyter notebook for Assignment 1 of the Machine Learning Foundations course. The assignment focuses on data preparation and feature engineering using the UCI Bank Marketing dataset, culminating in a Logistic Regression model as a sanity check.

### Dataset

The notebook uses the **bank-additional.csv** dataset from the [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing). It contains information about direct marketing campaigns conducted by a Portuguese banking institution. The prediction target is whether a client subscribes to a term deposit (`y`).

### Pipeline Order

The notebook implements the following ML pipeline in the correct order to avoid data leakage:

1. Identifying the Prediction Target
2. Data Loading and Exploratory Data Analysis
3. Task Ordering (Pipeline Justification)
4. Data Splitting (70/15/15, stratified)
5. Managing Missing Values
6. Encoding Categorical Variables
7. Feature Scaling
8. Feature Selection
9. Addressing Class Imbalance (SMOTE)
10. Training a Logistic Regression Model

### Requirements

- Python 3.11+
- pandas
- numpy
- scikit-learn
- imbalanced-learn
- matplotlib
- seaborn

### How to Run

1. Place `bank-additional.csv` in your Downloads folder (or update the path in the notebook).
2. Open the notebook:
   ```
   jupyter notebook assignment_1_salma_nsour.ipynb
   ```
3. Run all cells: **Kernel → Restart & Run All**

### License

MIT
