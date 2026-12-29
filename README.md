# Customer Churn Prediction
Which telecom customers are likely to leave, and how could we keep them?

**Tools:** Python, pandas, SQL (SQLite), scikit-learn
**Data:** Telco Customer Churn (Kaggle, by BlastChar)

## Findings
- 26.5% of customers churned
- Month-to-month: 42.7% churn vs 2.8% on two-year contracts
- First 12 months: 47.4% churn

## Model
- Logistic regression: ROC-AUC 0.842, precision 0.66, recall 0.57
- Random forest: ROC-AUC 0.845, precision 0.67, recall 0.52

## Output
`high_risk_customers.csv` lists 442 current customers with a risk score of 0.5 or higher and suggested actions (not yet tested).

## Run
Download the dataset zip as `archive.zip`, upload it to Colab and run the notebook.
