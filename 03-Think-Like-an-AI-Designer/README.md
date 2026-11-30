# 03 · Think Like an AI Designer

📄 **[Read the assignment (PDF)](Think_Like_an_AI_Designer.pdf)**

## Summary

This follows on from assignment 02. Here I design the forecasting model for Corporación Favorita:

- **Features:** past sales, promotion status, store type, store location, product family
- **Label:** unit sales for a given store and product family on a given day
- **Training vs. testing:** because this is time-series data, the split is by time (earlier years for training, later for testing) rather than random. That way the model is tested on real future periods instead of answers it has already seen.
- **False positives:** the model predicts a demand spike that doesn't happen. For example, it may over-weight "promotion = more sales" when a competitor runs a promotion at the same time.
- **False negatives:** the model under-predicts demand and the store runs out.

## Key decision: recall over precision

For a grocery retailer, missing a real spike in demand (a stockout that sends customers to competitors) costs more than occasionally overstocking. So the model should prioritize **recall**.
