# Minor Project 6: CNN Image Classification and Streamlit Application

**Student:** M Pallavi  
**Batch:** 2023–2027

## Part A: CNN Image Classification

### Dataset
MNIST: 60,000 training and 10,000 test grayscale images of handwritten digits (0–9).

### Preprocessing
- Pixel normalization by dividing by 255.
- Added channel dimension (28 × 28 × 1).
- Used sparse categorical cross-entropy.

### Model
- Two convolution layers.
- Max pooling layers.
- Flatten and dense layers.
- Dropout for reducing overfitting.
- Softmax output for 10 digit classes.

### Training
- Adam optimizer
- 5 epochs
- Batch size: 128
- Validation split: 10%

### Results
- Test accuracy: 98.92%
- Test loss: 0.033
- Incorrect predictions: 108 out of 10,000

## Part B: Streamlit Student Marks Calculator

### Features
- Accepts student name and marks in five subjects.
- Calculates total, percentage and grade.
- Displays subjects needing improvement and a bar chart.
- Validates empty names, non-numeric marks and marks outside 0–100.

### Grade Criteria
- O: 90% and above
- A: 75% and above
- B: 60% and above
- C: 40% and above
- F: Below 40%, or any subject below 40.

### Sample Result
- Total: 395/500
- Percentage: 79%
- Grade: A

## Conclusion
This project demonstrates handwritten digit classification using CNN and an input-driven Streamlit application.
