# Ecommerce Sales Dashboard (Power BI)

An interactive Power BI dashboard to analyse sales, profit and customer buying patterns.

![Dashboard](dashboard.png)

## Key numbers
| Metric | Value |
|---|---|
| Total Sales | ₹438K |
| Total Profit | ₹37K |
| Average Order Value | ₹875.54 |

## Insights
- Maharashtra leads in sales.
- Clothing makes up 63% of the quantity sold.
- COD is the most used payment mode (44% of quantity).
- May, July, September and December show a loss.

## Features
- Filters for Quarter and State
- Sales by state and customer
- Profit by month and sub-category
- Quantity by category and payment mode

## Tools
Power BI Desktop, DAX

```DAX
AOV = DIVIDE( SUM(Details[Amount]), DISTINCTCOUNT(Details[Order ID]) )
```
