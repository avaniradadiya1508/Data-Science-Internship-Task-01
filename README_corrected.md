
# Task 01: Data Preparation and Baseline Model

## Project Overview
This project uses the Breast Cancer Wisconsin dataset to understand basic data preparation and machine learning.

## Dataset Information
- Dataset: Breast Cancer Wisconsin
- Total Records: 569
- Input Features: 30
- Target Classes: Malignant and Benign

## Data Preparation
- Loaded the dataset using Scikit-learn.
- Converted data into a Pandas DataFrame.
- Checked missing values and duplicate records.
- Split data into 80% training and 20% testing sets.
- Used random_state=42 and stratification.

## Models Used

### 1. Baseline Model
Used DummyClassifier with the most_frequent strategy.

Baseline Accuracy: 63.16%

### 2. Logistic Regression
Trained and evaluated a Logistic Regression model.

**Logistic Regression Accuracy: 96.49%**

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Tools and Libraries
- Python
- Google Colab
- Pandas
- Scikit-learn

## How to Run
1. Open the notebook in Google Colab.
2. Run the notebook cells in order.
3. Review the model evaluation results.

## Model Comparison
- Baseline accuracy: 63.16%
- Logistic Regression accuracy: 96.49%

## Conclusion
A baseline model was created with 63.16% accuracy. Logistic Regression achieved 96.49% accuracy on the held-out test set, outperforming the baseline on this split.

Note: This project is for educational purposes only and is not intended for medical diagnosis.
