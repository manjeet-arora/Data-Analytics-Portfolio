 Retail Sales KPI Dashboard | Excel

## Project Overview

This project focuses on developing an interactive, formula-driven Sales KPI Dashboard for VoltKart, a fictional Indian consumer electronics retail brand.

The objective is to transform raw sales transaction data into a structured business reporting dashboard that provides visibility into overall sales performance, regional contribution, product performance, and revenue trends.

The dashboard is designed to help business stakeholders monitor key performance indicators and identify important patterns in sales data through a single-page view.

## Business Scenario

VoltKart operates across six sales regions in India, selling consumer electronics through multiple retail partners.

The business requires a centralized dashboard to monitor its sales performance and answer important business questions:

- What is the overall revenue and order performance?
- Which regions contribute the most to total revenue?
- Which products generate the highest revenue?
- How does sales performance vary across product categories and regions?
- What patterns can be observed in monthly revenue?

## Project Objectives

- Analyse overall sales performance using key performance indicators.
- Evaluate regional revenue contribution and average order value.
- Identify the top-performing products.
- Compare revenue across different product categories and regions.
- Examine monthly revenue trends.
- Build a dynamic dashboard that updates automatically when source data changes.

## Dataset Overview

The dataset contains 50 sales invoices representing a synthetic but realistic Indian electronics retail scenario.

| Attribute | Description |
|---|---|
| Total Invoices | 50 |
| Sales Regions | 6 |
| Product Categories | 5 |
| Distinct Products | 15 |
| Customer Accounts | 43 |
| Data Period | April–May 2026 |

**Key Dataset Fields:**
- Invoice Date
- Region
- State
- City
- Product
- Category
- Customer
- Units
- Unit Price
- Revenue

## Tools & Technologies

- Microsoft Excel
- Excel Formulas & Functions
- Conditional Formatting
- Data Visualization
- Dashboard Design

## Analysis & Methodology

The project follows a structured analytical process:

**1. Data Preparation**
- Reviewed the raw transaction dataset.
- Calculated revenue using Units × Unit Price.
- Organized sales information for further analysis.

**2. KPI Analysis**

Calculated key business performance metrics, including:

- Total Revenue
- Total Orders
- Total Units Sold
- Average Order Value (AOV)
- Year-over-Year Growth
- Unique Customer Count
- Regional Revenue Contribution
- Product Performance

**3. Regional Performance Analysis**

Compared all six sales regions based on revenue, order volume, average order value, and percentage contribution to total revenue.

**4. Product Performance Analysis**

Identified the top five revenue-generating products and evaluated their contribution to overall sales.

**5. Revenue Trend Analysis**

Used date-based calculations to analyse monthly revenue performance.

**6. Dashboard Development**

Created a single-page dashboard incorporating KPI cards, regional performance, top-performing products, monthly revenue trends, and a Region × Category heatmap.

## Excel Functions Used

| Function | Application |
|---|---|
| SUM | Total calculations |
| SUMIFS | Conditional revenue analysis |
| COUNTIFS | Conditional order counting |
| COUNTIF | Distinct count calculations |
| INDEX & MATCH | Dynamic data retrieval |
| IFERROR | Error handling |
| SUMPRODUCT | Unique customer counting |

## Key Findings & Business Insights

- Total revenue generated was ₹1,43,24,400 (approximately ₹1.43 crore).
- A total of 50 orders and 375 units were recorded.
- West was the highest revenue-contributing region, accounting for approximately 32.9% of total revenue.
- The top three regions contributed approximately 83.3% of overall revenue.
- South recorded a higher Average Order Value than West despite generating lower total revenue.
- Smart TV 55" was the highest revenue-generating product, contributing ₹18,09,300.
- The available dataset covers approximately five weeks, so the subsequent months should be treated as periods without available data rather than evidence of declining sales.

## Dashboard

The final dashboard consolidates the analysis into a single-page reporting view, making it easier to monitor sales performance and compare business metrics.

## Project Outcome

Developed a dynamic Excel-based Sales KPI Dashboard that converts raw retail transaction data into meaningful business metrics, regional comparisons, product performance analysis, and actionable business insights.

The project demonstrates the application of Excel formulas, conditional analysis, KPI reporting, and dashboard development in a practical retail business scenario.
