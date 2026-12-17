# Customer Transaction Prediction

## Project Overview
This project aims to predict customer transactions using Machine Learning classification algorithms.

The dataset contains 200,000 customer records and 200 input features. The project focuses on data analysis, model training, evaluation, and improving positive-class predictions.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Machine Learning Algorithms
1. Logistic Regression
2. Random Forest Classifier

## Project Workflow
1. Data Loading
2. Exploratory Data Analysis
3. Data Preprocessing
4. Target Distribution Analysis
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Feature Importance Analysis
9. Threshold Tuning
10. Model Comparison

## Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 91.32% |
| Random Forest (Threshold 0.5) | 89.98% |
| Random Forest (Threshold 0.3) | 87.39% |

### Threshold Tuning
Random Forest threshold tuning was performed to improve positive-class prediction.

At threshold 0.3:
- Precision: 37.42%
- Recall: 37.96%
- F1 Score: 37.69%

At threshold 0.2, recall improved to 82.21%.

## Feature Importance
The top important features identified by Random Forest include:
- var_81
- var_139
- var_12
- var_110
- var_53

## Project Files
- `Customer_Transaction_Prediction.ipynb` – Complete Jupyter Notebook with code, analysis, visualizations, and model evaluation.

## Conclusion
Logistic Regression achieved higher overall accuracy, while Random Forest provided feature importance insights and demonstrated the precision-recall trade-off through threshold tuning.

This project demonstrates the application of machine learning classification techniques for customer transaction prediction.
