# Sales Insights and Profitability Analysis

An interactive Tableau project designed to analyze sales performance, revenue trends, product performance, regional contribution, and profitability across categories and sales channels.

## Project Overview

This project uses a FY2025 sales dataset containing 600 order records to explore business performance and identify opportunities to improve profitability.

The project includes two interactive Tableau dashboards:

1. **Sales Performance Analytics Dashboard**
2. **Sales Profitability Analysis Dashboard**

## Project Objectives

- Analyze overall revenue, profit, orders, and profit margin.
- Track monthly sales performance.
- Compare sales performance across regions and product categories.
- Identify top-performing products.
- Examine the relationship between revenue and profit.
- Compare profit margins across categories, products, and sales channels.
- Provide actionable business recommendations based on findings.

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Revenue | ₹5,362,198 |
| Total Profit | ₹1,492,443 |
| Total Orders | 600 |
| Overall Profit Margin | 27.83% |

## Dashboard 1: Sales Performance Analytics

![Sales Performance Analytics Dashboard](sales_performance_dashboard_full.png)

### Dashboard Features

- KPI cards for Total Revenue, Total Profit, Orders, and Profit Margin.
- Monthly Sales Trend.
- Sales by Region.
- Sales by Category.
- Top 10 Products.
- Revenue vs Profit Analysis.
- Dynamic Sales Analysis using a Metric Selector parameter.

## Dashboard 2: Sales Profitability Analysis

![Sales Profitability Analysis Dashboard](profitability_analysis_dashboard.png)

### Profitability Analysis

The second dashboard provides a deeper analysis of profit margins across product categories, sales channels, and products.

**1. Category Profitability**

| Category | Profit Margin |
|---|---:|
| Office Supplies | 28.19% |
| Furniture | 28.14% |
| Electronics | 27.37% |
| Accessories | 27.13% |

Office Supplies records the highest category profit margin, while Accessories has the lowest.

**2. Sales Channel Profitability**

| Sales Channel | Profit Margin |
|---|---:|
| Retail | 29.67% |
| Online | 27.80% |
| Corporate | 26.33% |

Retail achieves the highest profit margin, whereas Corporate records the lowest.

**3. Product Profitability**

- Highest product margin: Printer Paper — 31.77%.
- Lowest product margin: Wireless Mouse — 25.31%.

### Key Business Recommendations

1. **Improve Corporate Channel Profitability:** Review pricing, discounts, and operating costs to improve the Corporate channel's profitability.
2. **Optimize Low-Margin Products:** Investigate the cost structure and discounting strategy of Wireless Mouse, Laptop Sleeve, and Headphones.
3. **Strengthen Retail Performance:** Analyze successful Retail practices and identify opportunities to apply them to other sales channels.
4. **Monitor Category Margins:** Track Accessories profitability regularly and identify opportunities to improve its margin.

## Tools and Technologies

- Tableau Desktop
- Data Visualization
- Calculated Fields
- Parameters
- Interactive Dashboards
- Profitability Analysis
- Business Intelligence

## Tableau Concepts Used

- Calculated Field: Profit Margin
- Dynamic Parameter: Metric Selector
- CASE Statements
- Aggregations and Sorting
- Bar Charts, Line Charts, and Scatter Plots
- Dashboard Design and Layout

## Project Files

| File | Description |
|---|---|
| `Sales_Performance_Analytics_Final.twbx` | Final packaged Tableau workbook |
| `sales_performance_dashboard_full.png` | Sales Performance dashboard preview |
| `profitability_analysis_dashboard.png` | Profitability dashboard preview |
| `Sales_Performance_Tableau_Summary_Final.pdf` | Project documentation and analysis |

## Dataset Information

The project uses a synthetic FY2025 sales dataset containing 600 order records.

The dataset includes fields related to order dates, regions, states, sales channels, categories, products, quantities, unit prices, discounts, revenue, cost, profit, and customer types.

*Note: The dataset is synthetic and intended for portfolio and analytical practice.*

## Conclusion

This project demonstrates the use of Tableau to transform sales data into meaningful business insights. By combining sales performance monitoring with detailed profitability analysis, the dashboards help identify performance gaps, understand product and channel profitability, and support data-driven business decisions.

