# E-commerce Return Analysis

This project uses Python to analyze product returns across categories, payment methods, delivery times, and discounts. It compares two baseline return classifiers and presents sales, return, and customer metrics in Power BI.

[Python notebook](ecommerce_return_rate.ipynb)

## Python results

The dataset contains **34,500 orders** across **27 columns**, with **1,903 returns** and **32,597 non-returns**, for a **5.52% return rate**. The notebook found zero duplicate rows.

| Model | Test accuracy | Return precision | Return recall | Return F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 94.48% | 0.00 | 0.00 | 0.00 |
| Random Forest | 94.48% | 0.00 | 0.00 | 0.00 |

Both models predicted every order as a non-return. Each correctly classified **6,519 non-returns** and missed **all 381 returns** in the 6,900-order test set. Their accuracy matches the majority-class baseline.

The Random Forest ranked price (0.1825), profit margin (0.1818), and shipping cost (0.1746) highest by feature importance.

## Power BI results

| Report page | Values shown in the screenshot |
| --- | --- |
| Executive Dashboard, March selected | 2,904 orders, 487.52K revenue, 160 returns, 0.06 displayed return rate, 167.88 average order value |
| Product & Return Analytics, East selected | 408 returns, 5.99 average delivery days, 10.03 average discount amount, 6.20 average shipping cost |
| Customer Insights & ML Predictions | 170.01 average order value, 43.47 average customer age, 28.12 average profit margin |

![Executive Dashboard](power-bi/executive-dashboard.png)

![Product and Return Analytics](power-bi/product-return-analytics.png)

![Customer Insights and ML Predictions](power-bi/customer-insights.png)

## Run the notebook

Install Jupyter, pandas (2.0 or later), matplotlib, seaborn, scikit-learn, and joblib. Start Jupyter in this project folder and supply the source CSV at `data/Kaggle_Ecommerce Data.csv`. The final cells write `feature_importance.csv` and `product_return_model.pkl` locally.
