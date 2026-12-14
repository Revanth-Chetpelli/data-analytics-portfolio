# Customer Churn Prediction

This project explores customer attrition and trains a Random Forest to classify customers as stayed or churned. The Power BI report summarizes historical attrition and shows a separate view of predicted churners.

[Python notebook](churn_prediction.ipynb)

## Python results

The notebook uses 100 trees and an 80/20 train-test split with random seed 42. The saved test run correctly classified 1,007 of 1,202 customers for **83.78% accuracy**. It identified 216 of 345 customers who churned.

| Class | Precision | Recall | F1 score | Test cases |
| --- | ---: | ---: | ---: | ---: |
| Stayed | 0.86 | 0.92 | 0.89 | 857 |
| Churned | 0.77 | 0.63 | 0.69 | 345 |

| Actual / Predicted | Stayed | Churned |
| --- | ---: | ---: |
| Stayed | 791 | 66 |
| Churned | 129 | 216 |

## Power BI results

The overview shows **6,418 customers**, **411 new joiners**, **1,732 churned customers**, and a **27.0% churn rate**. The prediction page shows **378 predicted churners**, with **246 female** and **132 male** customers in that view. The prediction page uses a different population from the notebook test set.

![Customer attrition overview](power-bi/attrition-overview.png)

![Examples of churn reasons](power-bi/churn-reasons.png)

![Predicted churners with customer identifiers masked](power-bi/attrition-predictions.png)

## Run the notebook

Install Jupyter, pandas, NumPy, matplotlib, seaborn, scikit-learn, joblib, and openpyxl. Start Jupyter in this project folder. Place the training workbook at `data/prediction_elements.xlsx` with the `vw_ChurnData` sheet. To run the scoring cells, place `churn_pred.xlsx` in the same data folder with the `vw_JoinData` sheet and matching feature categories. The scoring cells write `predicted_churners.xlsx`. Supply the input workbooks locally.
