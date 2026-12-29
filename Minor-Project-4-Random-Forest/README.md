# Minor Project 4: Random Forest – Diabetes Prediction

**Student:** M Pallavi

## Dataset
Pima Indians Diabetes Database (768 rows).

## Problem Statement
Predict diabetes using eight health measurements.

## Preprocessing
- Replaced invalid zeros with missing values.
- Applied median imputation.
- Used an 80/20 stratified train-test split.

## Model
Random Forest with 5-fold cross-validation.

Best parameters:
- max_depth: 4
- min_samples_leaf: 1
- n_estimators: 100

## Evaluation
- Accuracy: 0.727
- Precision: 0.586
- Recall: 0.759
- F1-score: 0.661

Confusion matrix:
- TN: 71
- FP: 29
- FN: 13
- TP: 41

## Key Findings
Glucose and BMI were the most important features. The model identified 41 of 54 diabetic cases in the test data.

## Conclusion
The model catches about three out of four diabetic cases, but also produces false alarms. This is an educational project and must not be used for medical diagnosis.
