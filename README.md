# CodeAlpha Credit Scoring

Machine Learning internship project at CodeAlpha.

## Objective
Predict an individual's creditworthiness (good or bad credit risk) from past financial data.

## Dataset
German Credit Risk dataset (1,000 borrowers) from Kaggle. Download it from Kaggle ("German Credit Risk - With Target") and upload it when the notebook asks.

## Approach
1. Exploratory data analysis (class balance, credit amount distribution)
2. Filled missing savings and checking account values with "unknown"
3. Feature engineering: Monthly payment, Age group
4. One-hot encoding and feature scaling
5. Trained Logistic Regression, Decision Tree, and Random Forest with balanced class weights
6. Evaluated with Accuracy, Precision, Recall, F1-Score, and ROC-AUC

## Results
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.690 | 0.489 | 0.733 | 0.587 | 0.734 |
| Decision Tree | 0.610 | 0.417 | 0.750 | 0.536 | 0.732 |
| Random Forest | 0.765 | 0.667 | 0.433 | 0.525 | 0.765 |

## Key Findings
- Logistic Regression was chosen as the best balanced model (highest F1, Recall 0.733).
- Random Forest had the highest ROC-AUC (0.765) but caught only 43% of risky borrowers.
- The engineered Monthly payment feature was the most important feature.

## How to Run
1. Download the dataset from Kaggle
2. Open the notebook in Google Colab
3. Upload the CSV when asked, then run all cells

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn