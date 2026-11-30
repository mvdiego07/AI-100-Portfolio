# 04 · Supervised ML: Credit Card Default Prediction

📓 **[Main notebook](credit_default_prediction.ipynb)** · [Practice notebook: Social Network Ads](practice_social_network_ads.ipynb)

**Dataset:** [Default of Credit Card Clients (Taiwan, 2005)](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset): 30,000 clients, 23 features

## Business problem

Can a bank predict which credit card clients will **default next month** from their credit limit, demographics, and last six months of bills and payments?

## What I did

1. Explored the data: 30,000 rows, no missing values, and categorical variables (sex, education, marriage) already stored as numbers
2. Split the data 80/20 (24,000 training, 6,000 testing)
3. Trained a **logistic regression** model, then a **decision tree** (max depth 3) to compare
4. Evaluated both with accuracy, a confusion matrix, precision and recall
5. Predicted the outcome for a new, made-up client and read the model coefficients

## Results

| Model | Accuracy | Precision (default) | Recall (default) |
|-------|---------:|--------------------:|-----------------:|
| Logistic regression | 80.1% | 0.65 | 0.19 |
| Decision tree (depth 3) | 82.1% | 0.67 | 0.36 |

## Key takeaway

Accuracy alone is misleading here. About 78% of clients don't default, so a model can score high while missing most defaulters. The decision tree caught almost twice as many real defaulters (475 vs. 252 of 1,313), which matters more to a bank than the small gain in accuracy.

*The practice notebook is an in-class warm-up: logistic regression predicting purchases from age and salary.*
