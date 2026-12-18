# Supply Chain Inventory Analytics

## 1. Project Overview

Supply Chain Inventory Analytics is a data analytics project focused on understanding sales performance, inventory availability, purchase orders, and supplier delivery performance.

The project uses Python for Exploratory Data Analysis (EDA) and Microsoft Power BI for interactive dashboard development. The objective is to transform supply chain data into meaningful insights that support better business decisions.

## 2. Problem Statement

Supply chain operations involve multiple activities, including sales, inventory management, purchasing, and product deliveries.

Without proper analysis, businesses may face inventory shortages, delivery delays, inefficient purchasing, and difficulty identifying sales trends.

This project analyzes supply chain data to identify important patterns, monitor operational performance, and support data-driven decisions.

## 3. Project Objectives

- Analyze sales and revenue performance.
- Understand inventory availability and stock status.
- Evaluate purchase order performance.
- Analyze supplier delivery delays.
- Identify trends, patterns, and outliers.
- Develop interactive dashboards for business monitoring.

## 4. Dataset Description

The project uses an Excel workbook containing multiple related supply chain datasets.

| Dataset | Records |
|---|---:|
| Sales | 10,000 |
| Inventory | 5,000 |
| Purchase Orders | 4,000 |
| Deliveries | 4,000 |

The datasets contain information about sales transactions, inventory quantities, purchase orders, suppliers, and delivery performance.

## 5. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Power BI
- Microsoft Excel
- Git and GitHub

## 6. Data Preparation and Cleaning

The datasets were inspected and prepared for analysis.

The data preparation process included:

- Understanding dataset structure and column names.
- Checking data types.
- Identifying missing values.
- Checking duplicate records.
- Reviewing incorrect or inconsistent values.
- Standardizing data where required.
- Preparing datasets for analysis and visualization.

## 7. Exploratory Data Analysis (EDA)

Python was used to perform Exploratory Data Analysis.

The analysis included:

- Dataset inspection and descriptive statistics.
- Missing-value and duplicate analysis.
- Sales performance analysis.
- Inventory stock-status analysis.
- Purchase order analysis.
- Supplier delivery performance analysis.
- Correlation analysis.
- Outlier detection using the Interquartile Range (IQR) method.

The Jupyter Notebook containing the analysis is available in the `python_analysis` folder.

## 8. Data Visualizations

The project includes visualizations to understand:

1. Monthly Sales Performance
2. Top 10 Products by Net Sales
3. Inventory Distribution by Stock Status
4. Purchase Order Value by Status
5. Distribution of Delivery Delays
6. Correlation Heatmap

These visualizations help communicate important trends and comparisons.

## 9. Power BI Dashboard

An interactive Power BI report was developed with the following pages:

- **Executive Overview:** Overall business and sales performance.
- **Inventory Optimization:** Inventory availability and stock status.
- **Supplier & Delivery Analytics:** Supplier performance and delivery analysis.

The report uses KPI cards, charts, filters, and interactive elements to support business analysis.

Dashboard screenshots are available in the `dashboard images` folder. The Power BI report is available in the `dashboard file` folder.

## 10. Key Business Insights

The analysis focuses on identifying:

1. Monthly sales trends and changes in revenue.
2. Products contributing the highest net sales.
3. Inventory categories requiring stock-management attention.
4. Purchase order value distribution across order statuses.
5. Supplier delivery performance and delay patterns.

The detailed findings should be interpreted using the results generated in the Python notebook and Power BI report.

## 11. Business Recommendations

1. **Improve Inventory Planning:** Monitor available stock, reorder levels, and safety stock to reduce stock shortages and improve inventory availability.

2. **Monitor Supplier Performance:** Track delivery delays and fill rates regularly to identify suppliers requiring improvement and support better purchasing decisions.

## 12. Project Structure

```text
Supply-Chain-Inventory-Analytics/
│
├── dataset/
├── python_analysis/
│   └── supply_chain_eda.ipynb
├── dashboard file/
├── dashboard images/
└── README.md
```

## 13. Conclusion

This project demonstrates how data analytics tools can be applied to supply chain operations. By combining Python-based EDA with Power BI dashboards, the project provides a structured approach to analyzing sales, inventory, purchasing, and delivery performance.

The analysis supports better operational monitoring and data-driven business decision-making.

## 14. Author

**Project:** Supply Chain Inventory Analytics  
**Domain:** Data Analytics  
**Tools:** Python, SQL (where applicable), Excel, Power BI, Git and GitHub

