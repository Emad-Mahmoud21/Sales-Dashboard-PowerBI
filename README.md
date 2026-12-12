# 💼 Sales Performance Dashboard (Power BI)

A Power BI dashboard that breaks one blended sales number into a clear story: which **channel, category, country and customer segment** actually drive profit.

## Data model
Star schema — **FactSales** (50,000 transactions, 2024–2025) + 7 dimensions: Product, Category, Customer, Date, Geography, Store, Sales Channel. 3 channels · 3 store formats · 8 countries.

## Insights
- Sales are concentrated in a few months — November highest, June clearly lowest.
- Profit margin ranges from ~12% (UAE) to 20%+ (Morocco).
- Returned & cancelled orders surfaced from raw data for the first time.

## Recommendations
Reduce returns & cancellations · focus on high-margin markets · targeted promotions for weak months.

## Repository
```
Sales_Dashboard.pbix
data/     # fact + dimension tables
docs/     # presentation (dashboard story)
```

## Tools
Power BI · Power Query · DAX · Data modelling

---
**Author:** Emad Mahmoud · [LinkedIn](https://www.linkedin.com/in/emad-mahmoud-09ab0a28a) · [GitHub](https://github.com/Emad-Mahmoud21)
