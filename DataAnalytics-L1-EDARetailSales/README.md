# EDA on Retail Sales Data

**Oasis Infobyte – Data Analytics Internship | Data Analytics – Level 1, Task 1**

## Project Overview
This project performs exploratory data analysis on the Sample Superstore retail sales dataset using Python. It explores sales trends, customer segments, product performance, category revenue, profitability, and relationships between numerical variables.

## Objectives
- Inspect the dataset structure, data types, and missing values.
- Calculate mean, median, mode, and standard deviation for numerical columns.
- Analyse monthly and quarterly sales trends.
- Review the available customer segments.
- Identify the top 10 best-selling products by quantity.
- Compare revenue and profit across product categories.
- Explore correlations between numerical variables.
- Present actionable business recommendations.

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook

## Repository Contents
- `Task1_EDA_Retail_Sales.ipynb` – analysis notebook with code, outputs, charts, observations, and recommendations.
- `Task1_EDA_Retail_Sales.html` – browser-friendly exported notebook.
- `Dataset/Sample - Superstore.csv` – dataset used for the analysis.
- `Screenshots/` – key chart outputs from the analysis.

## Key Findings
- November 2017 recorded the highest monthly sales in the dataset.
- Q4 2017 recorded the highest quarterly sales.
- Technology generated the highest revenue and profit among the three product categories.
- Furniture generated comparatively low profit relative to its revenue.
- The correlation analysis showed a negative relationship between discount and profit.
- Consumer was the largest customer segment by sales-record count.

## Dataset Limitation
The dataset does not contain customer age or gender columns. Therefore, age-group and gender breakdowns could not be performed. Customer Segment (Consumer, Corporate, and Home Office) is analysed separately as the available customer grouping; it is not a substitute for age or gender demographics.

## Screenshots
| Analysis | Screenshot |
|---|---|
| Monthly sales trend | [View](Screenshots/monthly_sales_trend.png) |
| Quarterly sales trend | [View](Screenshots/quarterly_sales_trend.png) |
| Customer segment distribution | [View](Screenshots/customer_segment_distribution.png) |
| Top 10 best-selling products | [View](Screenshots/top_10_best_selling_products.png) |
| Revenue by category | [View](Screenshots/revenue_by_category.png) |
| Correlation heatmap | [View](Screenshots/correlation_heatmap.png) |
| Profit by category | [View](Screenshots/profit_by_category.png) |

## Conclusion and Business Recommendations
1. Review Furniture pricing, discounting, and product costs to improve profitability.
2. Maintain inventory of frequently purchased products to support demand.
3. Continue strengthening Technology sales, which contribute the highest revenue and profit.
4. Monitor discount strategies because discounts have a negative correlation with profit.
5. Focus on retaining Consumer customers and exploring growth opportunities in the Home Office segment.

---
*The notebook uses a relative dataset path (`Dataset/Sample - Superstore.csv`) so it can be opened from this project folder.*
