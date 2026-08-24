# 🛒 E-Commerce Sales & Customer Analytics

An interactive **Power BI dashboard** designed to analyze e-commerce sales, customer behavior, profitability, and overall business performance.

## 📊 Project Overview

This project uses **Microsoft Power BI** to transform e-commerce sales data into meaningful business insights through interactive dashboards and analytical measures.

The dashboard helps understand:

* 💰 Overall sales and revenue performance
* 📈 Sales growth and trends
* 👥 Customer behavior and segmentation
* 🛍️ Product and category performance
* 🌎 Regional sales performance
* 💵 Profit and profitability
* 📅 Time-based sales analysis

## 🎯 Objectives

* Analyze overall e-commerce sales performance
* Identify high-performing products and categories
* Understand customer purchasing patterns
* Track sales and profit trends over time
* Compare current performance with previous periods
* Identify profitable and underperforming segments
* Create an interactive business intelligence dashboard

## 🛠️ Tools & Technologies

| Tool                      | Purpose                               |
| ------------------------- | ------------------------------------- |
| **Power BI**              | Dashboard development & visualization |
| **DAX**                   | Measures and analytical calculations  |
| **Power Query**           | Data cleaning & transformation        |
| **Data Modeling**         | Relationships between tables          |
| **Microsoft Excel / CSV** | Data source                           |

## 📌 Key Dashboard Features

### 💰 Sales Analysis

* Total Sales
* Total Profit
* Sales trends
* Sales growth percentage
* Year-over-year comparison

### 👥 Customer Analytics

* Customer-level sales analysis
* Customer purchasing behavior
* Customer contribution to revenue
* Customer segmentation

### 🛍️ Product Analysis

* Best-selling products
* Product category performance
* Sub-category analysis
* Sales and profit comparison

### 🌎 Regional Analysis

* Sales by region
* Regional profitability
* Geographic performance comparison

### 📅 Time Intelligence

The dashboard uses DAX time-intelligence calculations to analyze performance across different periods.

Example measures include:

```DAX
Total Sales =
SUM(Superstore[Sales])
```

```DAX
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DateTable[Date])
)
```

```DAX
Sales Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales]
)
```

## 🧩 Data Model

The project uses a structured Power BI data model with a dedicated **Date Table** and sales-related data.

The Date Table enables accurate:

* Year analysis
* Month analysis
* Quarterly analysis
* Previous-year comparisons
* Sales growth calculations
* Time-based filtering

## 📈 Insights

The dashboard can be used to identify:

* Which products generate the highest revenue
* Which categories are most profitable
* Which regions perform best
* How sales change over time
* How current sales compare with previous years
* Which customers contribute most to overall revenue

## 🖥️ Dashboard

Open the Power BI file:

**`E-COMMERCE SALES & CUSTOMER ANALYTICS.pbix`**

in **Microsoft Power BI Desktop** to explore the interactive dashboard.

> Note: The `.pbix` file requires Microsoft Power BI Desktop to open.


## 🚀 How to Use

1. Clone or download this repository.
2. Install **Microsoft Power BI Desktop**.
3. Open the `.pbix` file.
4. Refresh the data if required.
5. Use the dashboard filters and visualizations to explore the analysis.

## 🔐 Data & Security

* Do not commit passwords, API keys, database credentials, or other secrets.
* If the dashboard uses a private dataset, remove or anonymize sensitive customer information before publishing.
* Keep confidential source files outside the public repository.

## 👨‍💻 Author

**Arjun Shajan**

B.Tech — Artificial Intelligence & Data Science

### ⭐ If you find this project useful, consider giving the repository a star!

