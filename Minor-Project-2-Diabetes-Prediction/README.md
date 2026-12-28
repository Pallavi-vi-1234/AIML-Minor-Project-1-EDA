# Minor Project 2 – Diabetes Prediction using Logistic Regression

## Objective
Build a Logistic Regression model to predict whether a person has diabetes using the Pima Indians Diabetes Dataset.

## Dataset
Pima Indians Diabetes Dataset (Kaggle).

- Total records: 768
- Target variable: Outcome
- 0 = Non-diabetic
- 1 = Diabetic

## Features
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age

## Methodology
1. Load and inspect the dataset.
2. Identify invalid zero values.
3. Handle missing values using median imputation.
4. Split data using stratified sampling.
5. Apply StandardScaler.
6. Train balanced Logistic Regression.
7. Evaluate model performance.

## Evaluation Results

| Metric | Score |
|---|---:|
| Accuracy | 73.4% |
| Precision | 60.3% |
| Recall | 70.4% |
| F1-score | 65.0% |
| ROC-AUC | 0.813 |

## Conclusion
The model achieved an ROC-AUC of 0.813 on the reported test split. Glucose and BMI showed strong positive coefficients. This project is for educational purposes and is not intended for medical diagnosis.
