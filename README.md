# CodeAlpha_Disease_Prediction

CodeAlpha: Disease Prediction from Medical Data
Project Overview
This project was developed during my Machine Learning Internship at CodeAlpha. The goal was to create a predictive system capable of identifying the presence of heart disease in patients based on various medical diagnostic features.

Early detection of cardiovascular diseases is critical for healthcare providers to offer timely treatment and improve patient outcomes.

Objective
To analyze patient data including age, cholesterol levels, and blood pressure.

To implement and evaluate multiple classification algorithms.

To achieve a high Recall score, ensuring that potential disease cases are not missed.

Dataset
The project utilizes the UCI Heart Disease Dataset.

Source: UCI Machine Learning Repository

Features: 14 attributes including cp (chest pain type), trestbps (resting blood pressure), chol (cholesterol), and thalach (maximum heart rate).

Implementation Details
Algorithms Used: \* Random Forest Classifier (for robust ensemble learning)

Support Vector Machine (SVM) (for effective linear separation in scaled data)

Preprocessing:

Data cleaning and null value check.

Feature scaling using StandardScaler to normalize medical measurements.

Train-test split (80/20) for unbiased evaluation.

Technologies Used
Python

Scikit-learn

Pandas & NumPy

Seaborn & Matplotlib (for visualization)
