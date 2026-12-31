# AI-Assisted Retail Sales Analysis & Interactive Dashboard

## Project Overview
This project focuses on analyzing retail sales data using Microsoft Power BI to identify sales trends, product performance, profitability, and regional business performance.

An interactive dashboard is developed to transform raw sales data into meaningful business insights and support data-driven decision-making.

## Objectives
- Analyze overall retail sales and profit.
- Identify top-performing product categories.
- Understand monthly sales trends.
- Compare sales performance across different regions.
- Create an interactive dashboard using Power BI.

## Tools & Technologies
- Microsoft Power BI
- Microsoft Excel
- Power Query
- DAX (Data Analysis Expressions)
- GitHub

## Dataset
The project uses a synthetic retail sales dataset containing:

**Sales Table**
- Order ID
- Order Date
- Product ID
- Quantity
- Unit Price
- Sales Amount
- Profit
- Region

**Products Table**
- Product ID
- Product Name
- Product Category

## Dashboard Features

### KPI Cards
- Total Sales
- Total Profit
- Total Quantity
- Total Orders

### Interactive Visualizations
- Category-wise Sales Bar Chart
- Monthly Sales Trend Line Chart
- Region-wise Sales Donut Chart
- Region Slicer
- Product Category Slicer

## DAX Measures

```dax
Total Sales = SUM(SalesTable[Sales Amount])

Total Profit = SUM(SalesTable[Profit])

Total Quantity = SUM(SalesTable[Quantity])

Total Orders = DISTINCTCOUNT(SalesTable[Order ID])
```

## Key Insights
- Total sales are approximately 2.08 million.
- Total profit is approximately 411.54K.
- The Central region shows strong sales performance.
- May recorded the highest monthly sales.
- Fashion was identified as a leading product category.

## Business Recommendations
1. Focus on high-performing product categories to improve revenue.
2. Analyze regional performance to identify opportunities for sales growth.

## Project Deliverables
- Power BI Dashboard (.pbix)
- Retail Sales Dataset (.xlsx)
- Project Documentation (.docx)
- Power BI Theme (.json)

## Conclusion
This project demonstrates how Power BI can be used to analyze retail sales data and create interactive dashboards. It helps convert raw data into useful insights that support better business decisions.

---

**Project:** AI-Assisted Retail Sales Analysis & Interactive Dashboard  
**Domain:** Data Analytics  
**Developed Using:** Microsoft Power BI and Excel


## Dashboard Preview

<img width="960" height="540" alt="dashborad" src="https://github.com/user-attachments/assets/2a96c0ea-288f-4112-a0d2-6904d8078dbb" />

