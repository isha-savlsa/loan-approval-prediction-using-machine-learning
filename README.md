# Loan Approval Prediction Using Machine Learning

## Project Overview

This project focuses on predicting loan approval status using machine learning algorithms. It uses a loan approval dataset to analyze applicant information and identify the factors that influence loan approval decisions.

The project applies different classification and regression techniques to predict loan status and estimate loan amounts.

## Project Objectives

- Analyze and understand loan applicant data.
- Clean and preprocess the dataset.
- Handle categorical data using Label Encoding.
- Apply feature scaling using StandardScaler.
- Predict loan approval status using machine learning algorithms.
- Compare the performance of different classification models.
- Predict loan amounts using Linear Regression.
- Identify important features affecting loan approval.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Machine Learning Algorithms Used

### 1. Logistic Regression
Used to predict whether a loan application will be approved or rejected.

### 2. Decision Tree Classifier
Uses decision-making rules based on applicant information to classify loan applications.

### 3. Random Forest Classifier
Uses multiple decision trees to improve prediction performance and identify important features.

### 4. Linear Regression
Used to predict loan amounts based on applicant-related information.

## Data Preprocessing

The following preprocessing techniques are applied:

- Checking missing values.
- Identifying duplicate records.
- Cleaning column names.
- Encoding categorical variables using Label Encoder.
- Splitting data into training and testing sets.
- Scaling numerical features using StandardScaler.

## Model Evaluation

The classification models are evaluated using:

- Accuracy Score
- Classification Report
- Precision
- Recall
- F1-Score

The regression model is evaluated using:

- Root Mean Squared Error (RMSE)
- R-squared Score

## Data Visualization

The project includes:

- Decision Tree Visualization.
- Random Forest Feature Importance Graph.
- Data analysis and preprocessing outputs.

These visualizations help understand model decisions and the importance of different applicant features.

## Project Files

- `lab_1_2.py` – Python source code.
- `Lab_1_2.ipynb` – Jupyter Notebook containing the complete implementation.
- `loan_approval_dataset.csv` – Dataset used for analysis and model training.

## Conclusion

This project demonstrates how machine learning algorithms can help analyze loan applications and predict loan approval outcomes. By comparing different classification models and applying Linear Regression, the project provides a basic understanding of how data-driven techniques can support loan assessment and financial decision-making.

**Note:** This project is developed for educational and learning purposes. Model predictions should not be treated as the sole basis for real-world loan approval decisions.
