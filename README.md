# 📱 Mobile Sales Dashboard

![Power BI](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-blue?style=for-the-badge)

![Dashboard Preview](Snapshot%20of%20the%20dashboard.png) 

> **A comprehensive Power BI analysis of mobile phone sales data, providing insights into brand performance, payment preferences, and regional sales trends across India.**

## 📊 Key Features & Metrics

This dashboard provides a high-level overview of sales performance using the following Key Performance Indicators (KPIs) and visualizations:

## 📝 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Insights & Analysis](#-insights--analysis)
- [Conclusion](#-conclusion)

---

## 📖 Project Overview

This **Mobile Sales Dashboard** is designed to provide dynamic insights into the mobile phone market in India. It enables stakeholders to monitor sales performance, understand customer payment preferences, and track regional trends effectively.

**Key Objectives:**
* **Track Sales Performance:** Monitor total revenue and quantity sold to gauge market demand.
* **Analyze Regional Data:** Visualize sales distribution across key cities to identify high-performing regions.
* **Understand Customer Behavior:** Identify preferred payment methods (e.g., UPI, Debit Card) and popular mobile models.
* **Evaluate Trends:** Analyze sales patterns by month and day of the week to optimize inventory and marketing strategies.


### **1. Key Performance Indicators (KPIs)**
* **Total Revenue:** **2M** (Tracks the total income generated from mobile sales)
* **Total Quantity Sold:** **34** (Measures the total volume of units sold)
* **Total Transactions:** **8** (Counts the total number of distinct purchase transactions)
* **Average Price:** **46K** (Calculates the average selling price per unit)

### **2. Visualizations & Insights**
* **🌍 Total Sales by City (Map Visualization):**
    * Geospatial analysis of sales distribution across key Indian cities (Delhi, Mumbai, Lucknow, Chennai, etc.), highlighting regional demand hotspots.
* **📈 Total Quantity by Month (Line Chart):**
    * Time-series analysis showing sales trends throughout the year, identifying peak seasons (e.g., December spike).
* **⭐ Customer Ratings (Funnel Chart):**
    * Breakdown of customer feedback ratings (5-star to 1-star) to assess product satisfaction.
* **💳 Transactions by Payment Method (Donut Chart):**
    * Analysis of preferred payment modes (e.g., UPI, Debit Card, Credit Card) to understand customer financial behavior.
* **📱 Total Sales by Mobile Model (Bar Chart):**
    * Ranking of top-selling mobile models (e.g., iPhone 12) to identify bestsellers.
* **📅 Total Sales by Day Name:**
    * Analysis of sales volume by day of the week to pinpoint high-traffic shopping days (e.g., Sunday).

### **3. Interactivity (Slicers)**
* **Dynamic Filtering:** Users can filter the entire dashboard by:
    * **Mobile Model**
    * **Payment Method**
    * **Brand**
    * **Day Name**

## 🛠 Tech Stack & Workflow

This project leverages industry-standard tools and follows a structured data analysis workflow to ensure accuracy and performance.

### **Tech Stack**
* **Microsoft Power BI Desktop:** The primary tool used for dashboarding, data modeling, and visualization.
* **Power Query:** Used for the **ETL (Extract, Transform, Load)** process to clean and reshape the raw data.
* **DAX (Data Analysis Expressions):** utilized to create calculated measures and custom columns for advanced analytics.
* **Excel / CSV:** The source dataset containing the raw mobile sales records.

### **Project Workflow**
1.  **Data Connection:** Connected Power BI to the source data (Excel/CSV files).
2.  **Data Cleaning (ETL):**
    * Removed duplicates and handled missing values using Power Query.
    * Standardized column names and data types (e.g., currency, date formats) for consistency.
3.  **Data Modeling:** Established relationships between tables to enable accurate cross-filtering and slicing.
4.  **DAX Calculations:** Created explicit measures for key metrics such as *Total Revenue*, *Total Quantity*, and *Average Price*.
5.  **Dashboard Design:** Designed an interactive UI with slicers, navigation buttons, and tooltips to enhance user experience.

## 💡 Key Insights & Analysis

This dashboard provides a comprehensive analysis of the mobile market, revealing several critical business patterns:

* **📈 Seasonal Sales Trends:** Analyzes monthly sales data to identify peak periods and seasonal spikes in demand, helping in inventory planning.
* **🌍 Regional Performance:** Visualizes sales distribution across major Indian cities, highlighting high-performing regions versus areas with growth potential.
* **💳 Payment Preferences:** Breaks down transactions by payment method (e.g., UPI, Debit Card, Credit Card) to understand customer financial behavior.
* **📱 Product Popularity:** Ranks mobile models and brands by total quantity sold and revenue, quickly identifying best-sellers and underperforming units.
* **📅 Consumer Behavior:** Tracks sales volume by day of the week to pinpoint the most active shopping days for targeted marketing campaigns.
---

## 🚀 How to Run This Project

1.  **Download:** Clone this repository or download the `.pbix` file.
2.  **Open:** Launch **Microsoft Power BI Desktop**.
3.  **Load:** Open the file `Mobile Sales Dashboard.pbix`.
4.  **Interact:** Use the slicers on the top (Mobile Model, Brand, Payment Method) to filter the data and view specific insights.

---


[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/lavina-sonp)
