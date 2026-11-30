# 02 · Business Problem: Demand Forecasting

📄 **[Read the worksheet (PDF)](Chapter2_Demand_Forecasting_Worksheet.pdf)**

**Dataset:** [Store Sales – Time Series Forecasting (Corporación Favorita)](https://www.kaggle.com/competitions/store-sales-time-series-forecasting) on Kaggle

## Summary

A full plan for an AI solution, before any code is written. The business is Corporación Favorita, a large Ecuadorian grocery chain that needs to forecast sales for about 1,800 store and product-family combinations. Over-forecasting means spoiled perishable stock; under-forecasting means empty shelves and customers lost to competitors.

The worksheet covers:

- **The business problem:** why forecasting matters for cash flow, budgeting, supply chain and brand image, and who is affected
- **The data:** historical sales, promotions, store attributes, holidays and oil prices (Ecuador's economy depends heavily on oil), and where each would come from
- **The AI approach:** supervised learning that predicts a number (unit sales), so this is a regression problem, not classification
- **Data quality risks:** how missing records, store closures read as zero demand, or mislogged promotions would lead to systematically wrong orders

## Key takeaway

A model is only as trustworthy as its data. In forecasting, bad inputs push errors in both directions, toward wasted inventory or lost sales.
