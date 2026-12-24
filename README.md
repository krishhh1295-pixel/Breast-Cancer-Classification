# Breast Cancer Classification Using Machine Learning

## Project Overview
This project implements supervised machine learning classification algorithms using the Breast Cancer Wisconsin dataset available in the Scikit-learn library.

The objective is to classify tumors as **Malignant** or **Benign** using different classification techniques and compare their performance.

## Dataset
- Dataset: Breast Cancer Wisconsin Dataset
- Source: Scikit-learn
- Total Samples: 569
- Total Features: 30
- Target Classes:
  - 0 – Malignant
  - 1 – Benign

## Data Preprocessing
The following preprocessing steps were performed:

1. Loaded the breast cancer dataset from Scikit-learn.
2. Checked for missing values. No missing values were found.
3. Separated independent features and the target variable.
4. Split the dataset into 80% training and 20% testing data.
5. Applied StandardScaler for feature scaling.
6. Fitted the scaler only on the training data to prevent data leakage.

## Classification Algorithms
Five supervised machine learning algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Support Vector Machine (SVM)
5. k-Nearest Neighbors (k-NN)

## Model Evaluation
The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

A comparison was performed to identify the best-performing and worst-performing algorithms.

## Technologies Used
- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Conclusion
The five classification algorithms were implemented and evaluated using the Breast Cancer Wisconsin dataset. Their performance was compared using different evaluation metrics to identify the most suitable classification algorithm for this dataset.

## Project File
`CLASSIFICATION.ipynb` – Contains the complete Python code, preprocessing steps, model implementation, evaluation, and results.
