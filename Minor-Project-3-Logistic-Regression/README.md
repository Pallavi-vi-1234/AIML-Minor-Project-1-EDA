# Minor Project 3 – Diabetes Prediction using Logistic Regression

## Objective
Predict diabetes outcomes using the Pima Indians Diabetes Dataset.

## Dataset
- Dataset: Pima Indians Diabetes Database
- Source: Kaggle
- Records: 768
- Target: Outcome (0 = Non-diabetic, 1 = Diabetic)

## Input Features
Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction and Age.

## Workflow
1. Load and inspect the dataset.
2. Identify and replace invalid zero values.
3. Split data into training and testing sets.
4. Apply median imputation.
5. Scale features using StandardScaler.
6. Train a balanced Logistic Regression model.
7. Evaluate the model and interpret coefficients.

## Evaluation Results

| Metric | Result |
|---|---:|
| Accuracy | 73.4% |
| Precision | 60.3% |
| Recall | 70.4% |
| F1-score | 65.0% |
| ROC-AUC | 0.813 |

## Conclusion
The reported model detected 38 of 54 diabetic cases in the test set. The project demonstrates data cleaning, preprocessing and binary classification.

**Limitation:** This project is for educational purposes and is not intended for medical diagnosis.
