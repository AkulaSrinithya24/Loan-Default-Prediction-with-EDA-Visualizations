# Loan Default Prediction with EDA & Visualizations

## Project Overview

This project focuses on predicting loan defaults using borrower financial information, employment details and loan characteristics.

The project combines Exploratory Data Analysis (EDA), data visualization and Machine Learning classification algorithms to identify borrowers who may be at risk of defaulting.

## Objectives

- Analyze borrower financial and personal information.
- Identify patterns associated with loan defaults.
- Perform exploratory data analysis and visualization.
- Build classification models to predict loan defaults.
- Compare Logistic Regression and Random Forest.
- Identify important features influencing model predictions.
- Predict default probabilities for new loan applicants.

## Dataset

**Dataset:** Loan Default Prediction Dataset

**Source:** Kaggle

The dataset contains 255,347 records and 18 original columns.

### Important Features

- Age
- Income
- LoanAmount
- CreditScore
- MonthsEmployed
- NumCreditLines
- InterestRate
- LoanTerm
- DTIRatio
- Education
- EmploymentType
- MaritalStatus
- HasMortgage
- HasDependents
- LoanPurpose
- HasCoSigner

**Target Variable:** Default

- 0 – Non-default
- 1 – Default

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. Data Loading and Understanding
2. Data Cleaning
3. Missing Value and Duplicate Checks
4. Exploratory Data Analysis
5. Numerical Feature Analysis
6. Categorical Feature Analysis
7. Correlation Analysis
8. Feature Selection
9. Categorical Encoding
10. Feature Scaling
11. Train-Test Split
12. Logistic Regression
13. Random Forest Classification
14. Classification Threshold Tuning
15. Model Evaluation
16. Feature Importance Analysis
17. New Applicant Prediction

## Exploratory Data Analysis

The following visualizations were created:

- Loan Default Distribution
- Age vs Loan Default
- Income vs Loan Default
- Credit Score vs Loan Default
- Loan Amount vs Loan Default
- Interest Rate vs Loan Default
- Debt-to-Income Ratio vs Loan Default
- Employment Duration vs Loan Default
- Default Rate by Employment Type
- Default Rate by Loan Purpose
- Default Rate by Co-signer
- Correlation Heatmap

## Key Findings

- Approximately 11.61% of borrowers defaulted.
- Default borrowers had a lower median income than non-default borrowers.
- Default borrowers had a higher median loan amount.
- Higher median interest rates were observed among default borrowers.
- Unemployed borrowers had the highest observed default rate among employment categories.
- Borrowers with co-signers had a lower observed default rate.
- Age, Interest Rate, Income and Loan Amount were among the most important Random Forest features.

These findings describe patterns in the dataset and do not establish causal relationships.

## Machine Learning Models

Two classification algorithms were implemented:

### 1. Logistic Regression

Used as the baseline classification model.

### 2. Random Forest Classifier

Used to capture more complex patterns in borrower data.

Class weighting was applied to address the imbalanced target variable.

Classification threshold tuning was performed using a validation dataset to improve the balance between precision and recall.

## Model Performance

| Metric | Logistic Regression | Tuned Random Forest |
|---|---:|---:|
| Accuracy | 67.64% | 82.28% |
| Precision | 21.95% | 30.56% |
| Recall | 69.90% | 41.38% |
| F1-score | 33.41% | 35.16% |
| ROC-AUC | 75.32% | 73.79% |

The tuned Random Forest achieved a higher F1-score, while Logistic Regression achieved higher recall.

The final model selection depends on the business importance of identifying defaulters versus minimizing false alarms.

## Feature Importance

The top features identified by Random Forest included:

1. Age
2. Interest Rate
3. Income
4. Loan Amount
5. Months Employed
6. Credit Score
7. Debt-to-Income Ratio

## Prediction Example

The trained model was used to estimate the default probability of a new sample loan applicant.

- Estimated default probability: 29%
- Classification threshold: 20%
- Model output: Potential Default

## Project Outputs

- Exploratory data analysis visualizations
- Model comparison results
- Confusion matrices
- Classification reports
- Feature importance visualization
- New applicant prediction
- Saved Random Forest model
- Saved classification threshold

## How to Run the Project

1. Download the dataset from Kaggle.
2. Open the notebook in Google Colab.
3. Upload the dataset.
4. Execute the notebook cells in order.
5. Review the EDA visualizations.
6. Train and evaluate the classification models.
7. Generate predictions for new applicants.

## Conclusion

This project demonstrates the application of data analysis and Machine Learning techniques to loan default prediction.

Logistic Regression and Random Forest were implemented and compared using multiple evaluation metrics. Threshold tuning was also performed to improve Random Forest's ability to identify potential defaulters.

The project provides practical experience in financial risk analysis, imbalanced classification, model evaluation and data-driven decision-making.

 
