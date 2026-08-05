# 📊 Global Superstore Executive Sales Dashboard | Power BI

This project demonstrates an end-to-end Business Intelligence solution developed in Power BI using the Global Superstore dataset.

The objective was to transform raw transactional data into an interactive executive reporting solution that enables leadership to monitor sales, profitability, customer behaviour, product performance, and regional trends.

The solution includes data preparation in Power Query, star-schema data modelling, reusable DAX measures, interactive visualizations, drill-down analysis, and actionable business recommendations.

---

## 📌 Project Overview

Business leaders need timely and reliable information to monitor performance, identify risks, evaluate growth opportunities, and make informed strategic decisions.

This Power BI dashboard provides an executive-level view of Global Superstore performance across:

* Sales
* Profitability
* Customers
* Products
* Categories
* Markets
* Regions
* Discounts
* Shipping
* Time periods

Users can interact with slicers, drill-through pages, dynamic titles, and cross-filtering to explore performance across different business dimensions.

---

## 🎯 Project Objective

Develop an interactive executive Power BI dashboard to analyze the Global Superstore dataset across sales, profitability, customers, products, and regional performance.

The dashboard enables leadership to:

* Monitor key performance indicators.
* Identify sales and profitability trends.
* Evaluate customer, product, category, and regional performance.
* Detect loss-making products and margin risks.
* Understand the effect of discounts on profitability.
* Support strategic decision-making through interactive analysis.

---

## ❓ Business Questions

The dashboard was designed to answer the following business questions:

* What are the company’s total sales, profit, and profit margin?
* Which markets and regions generate the highest sales and profit?
* Which product categories and sub-categories perform best?
* Which products are profitable and which consistently generate losses?
* How do discount levels affect profitability?
* Which customers contribute the most revenue and profit?
* How does business performance change over time?
* Which months demonstrate the strongest and weakest performance?
* Which customer segments contribute the largest share of sales?
* Which shipping methods are used most frequently?
* Which regions present the greatest opportunities for improvement?

---

## 🛠️ Tools and Technologies

* **Power BI Desktop**
* **Power Query**
* **DAX — Data Analysis Expressions**
* **Data Modelling**
* **Star Schema**
* **Microsoft Excel**

---

## 📂 Dataset

**Source:** Global Superstore Dataset

The dataset contains transactional and business information related to:

* Orders
* Customers
* Products
* Categories
* Sub-categories
* Sales
* Profit
* Quantity
* Discounts
* Markets
* Regions
* Customer segments
* Shipping modes
* Order priorities
* Order dates
* Ship dates

---

## 🧹 Data Preparation and Quality Validation

The following preparation and validation activities were completed before developing the dashboard:

* Verified and corrected column data types, particularly date fields.
* Removed the Postal Code column because it was not required for the analysis.
* Performed duplicate validation and confirmed that all records were unique.
* Retained valid records containing negative profit values because they represent legitimate business losses.
* Retained the original Order Priority field for analysis without modification because no business rules were available to recalculate priority levels.
* Created a calculated Shipping Days column using:

```DAX
Shipping Days =
FactSales[Ship Date] - FactSales[Order Date]
```

* Created a dedicated Calendar table to support time-intelligence calculations.
* Established an active relationship between the Calendar table and Order Date.
* Created dimensional tables for customers, products, markets, and dates.
* Built a star-schema data model.
* Developed reusable DAX measures for executive reporting.
* Validated KPI totals and report calculations for consistency.

---

## 🏗️ Data Model

The report follows a **star-schema design** to improve analytical performance, scalability, consistency, and ease of maintenance.

### Fact Table

* **FactSales**

### Dimension Tables

* **DimCalendar**
* **DimCustomer**
* **DimProduct**
* **DimMarket**

### Supporting Tables

* **Measures**
* **Metadata**

The fact table contains transactional sales records, while the dimension tables provide descriptive attributes used for filtering, grouping, and analysis.

---

## 🔄 Project Architecture

```text
Global Superstore Dataset
          │
          ▼
     Power Query
          │
          ▼
Data Cleaning and Validation
          │
          ▼
 Star-Schema Data Model
          │
          ▼
      DAX Measures
          │
          ▼
Interactive Power BI Report
          │
          ▼
Business Insights and Recommendations
```

---

# 📊 Dashboard Pages

## 1️⃣ Executive Dashboard

Provides a high-level overview of overall business performance.

### KPIs

* Total Sales
* Total Profit
* Profit Margin
* Total Orders
* Total Customers
* Average Order Value

### Visuals

* Monthly Sales Trend
* Sales by Market
* Profit by Market
* Sales by Category
* Profit by Category
* Order Priority Analysis

---

## 2️⃣ Sales and Profit Analysis

Provides detailed analysis of sales and profitability across markets, regions, categories, customers, products, and time periods.

### Analysis Included

* Monthly Sales Trend
* Monthly Profit Trend
* Year-over-Year Sales Performance
* Sales by Region
* Profit by Region
* Sales by Market
* Profit by Market
* Top Customers
* Top Products
* Shipping Performance

---

## 3️⃣ Product and Category Insights

Analyzes product-level and category-level performance, including profitable and loss-making products.

### KPIs

* Total Products
* Profitable Products
* Loss-Making Products
* Percentage of Profitable Products
* Percentage of Loss-Making Products

### Visuals

* Category Performance
* Product Profitability
* Top Products
* Bottom Products
* Product Distribution
* Profit by Sub-category

---

## 4️⃣ Region and Customer Insights

Provides detailed analysis of customer profitability, regional performance, and revenue contribution.

### Analysis Included

* Regional Performance
* Customer Profitability
* Top Customers
* Customer Sales Contribution
* Regional Profit Drivers
* Market Comparison
* High-value Customer Analysis

---

## ✨ Key Features

* Interactive dashboard navigation
* Executive KPI cards
* Dynamic report titles
* Drill-through analysis
* Interactive slicers
* Cross-filtering
* Responsive dashboard layout
* Reusable DAX measures
* Business-focused KPIs
* Time-intelligence calculations
* Executive reporting design
* Product profitability analysis
* Customer and regional segmentation

---

## 📈 Key Performance Indicators

The dashboard includes the following key measures:

* Total Sales
* Total Profit
* Profit Margin
* Total Orders
* Total Customers
* Average Order Value
* Total Products
* Profitable Products
* Loss-Making Products
* Percentage of Profitable Products
* Percentage of Loss-Making Products
* Sales Growth
* Profit Growth

---

## 📐 DAX Highlights

Reusable DAX measures developed for the report include:

```DAX
Total Sales =
SUM(FactSales[Sales])
```

```DAX
Total Profit =
SUM(FactSales[Profit])
```

```DAX
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

```DAX
Total Orders =
DISTINCTCOUNT(FactSales[Order ID])
```

```DAX
Total Customers =
DISTINCTCOUNT(FactSales[Customer ID])
```

```DAX
Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)
```

Additional measures include:

* Total Products
* Product Profit
* Profitable Products
* Loss-Making Products
* Sales Growth Percentage
* Profit Growth Percentage

---

# 📷 Dashboard Preview

## Executive Dashboard

<img width="1521" height="942" alt="Executive Dashboard" src="https://github.com/user-attachments/assets/6e3a4f41-6e65-4fa8-8405-b8e876776c4f" />

---

## Sales and Profit Analysis

<img width="1595" height="895" alt="Sales and Profit Analysis" src="https://github.com/user-attachments/assets/9d39979e-81ee-407c-8a56-70377742cb25" />

---

## Product and Category Insights

<img width="1571" height="907" alt="Product and Category Insights" src="https://github.com/user-attachments/assets/5013d63d-7413-487a-8dab-428e79bf02fd" />

---

## Region and Customer Insights

<img width="1597" height="921" alt="Region and Customer Insights" src="https://github.com/user-attachments/assets/99541d94-5d89-4453-a052-548c657c75b9" />

---

## Data Model

<img width="1460" height="862" alt="Global Superstore Data Model" src="https://github.com/user-attachments/assets/ea75c56f-8f05-47e1-bdea-a684ea53ac21" />

---

# 📊 Executive Summary

## Overall Business Performance

* The Global Superstore generated **$12.64 million in total sales** and **$1.47 million in total profit**.
* The business achieved an overall **profit margin of 11.61%**.
* The company processed approximately **25,000 orders** across **1,590 customers**.
* The business manages **3,790 products**.
* Of these products, **3,114 are profitable**, while **676 are loss-making**.
* Approximately **18% of products generate losses**, creating opportunities for pricing optimization, inventory review, or product rationalization.
* Sales and profit declined in **February**, while **November recorded the strongest performance**, indicating seasonal demand.
* **Canada achieved the highest profit margin at 26.6%**.
* The **Central Region generated the highest overall profit**.

---

## 💰 Sales Insights

* **APAC and EU** were the highest-performing markets by total sales.
* **Technology** was the strongest-performing category, generating the highest sales and profit.
* The **Consumer segment** contributed the largest share of overall sales.
* The **Home Office segment** contributed the smallest share of overall sales.
* **Standard Class shipping** accounted for approximately 60% of all orders.
* **Phones** were the highest-selling product sub-category.
* Sales demonstrated a positive year-over-year trend.
* Business performance was particularly strong during the fourth quarter.
* November recorded the highest sales and profit performance.

---

## 📦 Product Insights

* **Copiers generated the highest overall profit**, followed closely by Phones.
* Office Supplies contained the largest number of loss-making products.
* Furniture had the second-largest number of loss-making products.
* Approximately 18% of the product portfolio generated losses.
* Several low-profit and loss-making stock-keeping units should be reviewed for pricing, discounting, inventory, or discontinuation.
* Product decisions should consider both sales volume and profit contribution rather than revenue alone.

---

## 👥 Customer and Regional Insights

* Customer revenue was concentrated among a relatively small group of high-value customers.
* **Tamara Chand was the most profitable customer**.
* Regional performance varied significantly across the business.
* High-performing markets such as APAC and EU can serve as benchmarks for lower-performing markets.
* The variation between regional sales and profitability indicates opportunities to improve pricing, discounting, product mix, and operational practices.

---

## 🏷️ Discount and Profitability Analysis

* Average profit decreased as discount levels increased.
* Orders with discounts above 40% generated the weakest profitability.
* Aggressive discounting eroded profit margins.
* High-discount transactions should be reviewed to determine whether sales growth justifies the reduction in margin.
* Management should maintain competitive pricing while introducing stronger controls for high-discount transactions.

---

# 💡 Recommended Business Actions

Based on the analysis, the following strategic actions are recommended:

### Product and Pricing Strategy

* Increase investment in high-performing Technology products.
* Review pricing and discount strategies for consistently loss-making products.
* Prioritize product reviews within Office Supplies and Furniture.
* Evaluate low-performing products for repricing, inventory reduction, or discontinuation.
* Monitor profit contribution alongside sales volume when evaluating products.

### Discount Management

* Review transactions with discounts above 40%.
* Introduce discount thresholds or approval controls for high-discount orders.
* Evaluate whether high discounts create sufficient incremental sales to justify reduced margins.
* Apply more targeted promotions instead of broad discounting.

### Market and Regional Strategy

* Replicate successful sales strategies from APAC and EU across lower-performing markets.
* Use high-performing regions as benchmarks for pricing, product mix, and customer engagement.
* Investigate regions with strong sales but weaker profitability.
* Develop market-specific improvement plans based on regional performance.

### Customer Strategy

* Strengthen customer-retention and loyalty programs for high-value customers.
* Focus marketing campaigns on profitable customer segments.
* Develop targeted engagement strategies for customers with high sales and profit contribution.
* Monitor customer concentration risk and identify opportunities to expand the high-value customer base.

### Inventory and Operations

* Increase inventory support for consistently high-performing and high-margin products.
* Reduce inventory exposure for persistently loss-making products.
* Review shipping methods and order-priority patterns for operational efficiency.
* Align inventory planning with seasonal demand patterns.

### Seasonal Planning

* Prepare inventory and promotional campaigns for stronger fourth-quarter demand.
* Investigate the causes of weaker February performance.
* Use historical seasonal patterns to improve forecasting, staffing, and inventory allocation.

---

## 🚀 Project Outcomes

This dashboard enables decision-makers to:

* Monitor overall sales and profitability.
* Compare performance across products, customers, markets, and regions.
* Identify high-performing and loss-making products.
* Evaluate the relationship between discounts and profit.
* Track monthly and year-over-year performance.
* Identify seasonal sales patterns.
* Recognize high-value customers.
* Compare revenue growth with profitability.
* Make informed, data-driven business decisions.

---

## ⚠️ Challenges and Solutions

* Designed an efficient star schema to improve report performance and simplify analysis.
* Standardized date and numeric formats before developing calculations.
* Preserved negative-profit records to support accurate loss analysis.
* Developed reusable DAX measures to maintain calculation consistency.
* Validated table relationships and filter directions to prevent inaccurate KPIs.
* Created a Calendar table to support month, quarter, and year-over-year analysis.
* Balanced detailed analytical content with executive-level readability.
* Maintained consistent navigation and formatting across four dashboard pages.

---

## 💼 Skills Demonstrated

* Business Intelligence
* Data Cleaning
* Data Validation
* Data Modelling
* Star-Schema Design
* Data Visualization
* Dashboard Design
* DAX
* Power Query
* ETL
* KPI Development
* Time-Intelligence Analysis
* Product Profitability Analysis
* Customer Analysis
* Regional Analysis
* Executive Reporting
* Analytical Thinking
* Data Storytelling
* Business Recommendations

---

## 📁 Repository Structure

```text
Global-Superstore-Executive-Dashboard/
│
├── Dataset/
├── Power BI/
├── Images/
├── Documentation/
├── README.md
└── Global Superstore.pbix
```

---

## 🚀 Live Dashboard

👉 **[View the Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMmJjM2M1Y2YtOTBmZS00ZmQ0LWE2N2UtZmE4ZGUzZDZlYjFkIiwidCI6IjdmYTVlZDRlLWFmM2UtNDMzZi1iYjEzLTg4NzE0ODc3ZmQ3NSJ9)**

> Open the report to explore its dashboard pages, filters, slicers, drill-through functionality, and interactive visualizations.

---

## 📝 Conclusion

The Global Superstore Executive Sales Dashboard provides leadership with a comprehensive and interactive view of performance across sales, profitability, products, customers, markets, and regions.

The dashboard enables executives to quickly identify growth opportunities, monitor key business drivers, recognize profitability risks, and evaluate performance through intuitive visualizations and dynamic filtering.

The analysis highlights strong performance within Technology, APAC, and EU while identifying profitability risks related to aggressive discounting and loss-making products. These findings support targeted actions involving pricing, inventory, customer retention, market strategy, and seasonal planning.

---

## 👤 Author

**Jalpaben Modi**

**Data Analyst | Power BI | SQL | Excel | Python**

* 💼 [LinkedIn](https://www.linkedin.com/in/jalpamodi90/)
* 💻 [GitHub](https://github.com/jeykayaem)

---

⭐ If you found this project helpful or interesting, please consider starring the repository and connecting with me on LinkedIn.
