# Ecommerce Sales Dashboard (Power BI)

An interactive Power BI dashboard to track sales, profit, quantity and order value.

![Dashboard](dashboard.png)

## Key Numbers
| Metric | Value |
|---|---|
| Total Sales | ₹438K |
| Total Profit | ₹37K |
| Profit Margin | 8.4% |
| Average Order Value | ₹875.54 |

## Insights
- Maharashtra has the highest sales.
- Clothing has the highest quantity (63%) and profit margin (9.2%).
- May, July, September and December show losses.
- Cash on Delivery is the most used payment mode (44% of quantity).

## Features
- Quarter and State filters
- Monthly profit, sales by state, top customers and top sub-categories
- DAX measure for profit margin:

```
Profit Margin % = DIVIDE(SUM(Details[Profit]), SUM(Details[Amount]))
```

## Tools
Power BI, DAX
