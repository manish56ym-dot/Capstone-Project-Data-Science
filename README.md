# Capstone Project: Car Purchase Prediction (Japan to India)

> **Status: in progress.** The first version runs from start to end, but the results still need checking and a proper write-up.

A Japanese car company wants to enter the Indian market and believes the two markets are similar. This project trains a model on Japanese customers and uses it to estimate which Indian customers are likely to buy.

## Approach

1. `01_Analysis.ipynb`: prepare the Japanese data (encode gender, group car age, standardise income).
2. `02_Analysis.ipynb`: prepare the Indian data the same way.
3. `03_final.ipynb`: train a logistic regression on 40,000 Japanese customers, then predict for 70,000 Indian customers.

## Limits to keep in mind

- The model assumes Indian customers behave like Japanese customers. The Indian data has no purchase column, so the predictions cannot be checked for accuracy.
- Income is standardised separately in each country, so it means "high or low within that country".

## Tools

Python, Pandas, NumPy, scikit-learn, statsmodels
