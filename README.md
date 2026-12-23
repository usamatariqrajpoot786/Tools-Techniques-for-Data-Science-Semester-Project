# Bank Loan Approval Prediction using Machine Learning
Tools and Techniques for Data Science project by Usama Tariq (2604853) and Mujeeb ur Rehman (2604865).

## Problem
Predict whether a loan application is Approved (1) or Rejected (0).

## Dataset
Kaggle loan approval dataset, 4,000 rows, 13 columns: `data/bank_loan_approval_4000.csv`.
Source link: https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset

## Setup and run
    pip install -r requirements.txt
    jupyter notebook notebooks/Semester_Project_Code_TTDS.ipynb
Run all cells from top to bottom. In Google Colab, upload the CSV next to the notebook.

## Workflow
Data checks, EDA, encoding, stratified 70/15/15 split, scaling (fitted on train), tuning on validation, final test.

## Results
| Model | Validation accuracy | Test accuracy | Test F1 |
|---|---|---|---|
| Logistic Regression | 83.2% | 82.3% | 78.8% |
| Random Forest | 83.2% | 82.2% | 79.0% |

## Structure
`data/`, `notebooks/`, `figures/`, `requirements.txt`
