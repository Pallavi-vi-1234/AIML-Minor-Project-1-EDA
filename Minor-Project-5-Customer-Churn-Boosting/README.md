# Minor Project 5: Customer Churn Prediction with Boosting

**Student:** M Pallavi

## Dataset
Telco Customer Churn (IBM sample data), containing 7,043 rows and 21 columns.

## Objective
Predict which customers are likely to leave and identify important churn patterns.

## Data Cleaning
- Converted TotalCharges to numeric values.
- Replaced 11 blank values with 0.
- Checked for duplicates.
- Dropped customerID.
- Applied one-hot encoding to categorical features.

## Observations
- 27% of customers left.
- Month-to-month contract churn: 43%.
- One-year contract churn: 11%.
- Two-year contract churn: 3%.
- Fiber optic churn: 42%.
- DSL churn: 19%.
- Median tenure: 10 months for leavers and 38 months for stayers.

## Model
Gradient Boosting Classifier:
- 100 estimators
- Maximum depth: 3
- Learning rate: 0.1
- 80/20 stratified train-test split

## Evaluation
- Cross-validation ROC-AUC: 0.846
- Test ROC-AUC: 0.842

### Threshold 0.5
- Accuracy: 0.798
- Precision: 0.655
- Recall: 0.508
- F1-score: 0.572

### Threshold 0.3
- Accuracy: 0.755
- Precision: 0.527
- Recall: 0.751
- F1-score: 0.620

## Key Findings
Tenure, fiber optic internet and electronic check payment were important features.

## Conclusion
Lowering the classification threshold to 0.3 identifies more customers likely to leave, but produces more false alarms. The results show patterns, not causes.

## Limitations and Future Work
- Uses one sample dataset without dates.
- Threshold comparison was performed on test data.
- Future work includes parameter tuning, cross-validated threshold selection and XGBoost.
