# 05 · Unsupervised ML: Credit Card Customer Segmentation

📓 **[Main notebook](credit_card_customer_clustering.ipynb)** · [Practice notebook: Wine clustering](practice_wine_clustering.ipynb)

**Dataset:** [Credit Card Dataset for Clustering](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata): about 9,000 card holders, 17 behavioral features over 6 months

## Business problem

Without any labels, can we find natural groups of customers based on how they use their credit cards, and could a bank use those groups?

## What I did

1. Dropped the customer ID, filled missing values with medians, and standardized all 17 features
2. Used the **elbow method** to choose k = 4 clusters
3. Ran **K-Means** and **hierarchical clustering** (Ward linkage) and compared the two with a crosstab
4. Used **PCA** to reduce 17 features to 2 dimensions and visualize the clusters

## Results

K-Means found four customer segments:

| Segment | Customers |
|---------|----------:|
| Low-activity customers | 3,977 |
| Frequent everyday buyers | 3,367 |
| Cash-advance users | 1,197 |
| High spenders | 409 |

- Hierarchical clustering found the same four segments and put **about 79% of customers in the same group**, which suggests the segments are real patterns.
- PCA's two components capture **47.6%** of the variance (27.3% + 20.3%), mainly reflecting purchasing activity and cash-advance use.

## Business use

Target rewards at high spenders, re-engage inactive customers, and keep an eye on risk among customers who depend on cash advances.

*The practice notebook is an in-class warm-up: K-Means and PCA on the classic wine dataset (3 clusters; PCA explains 57.4% of the variance).*
