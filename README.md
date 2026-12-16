# Swiggy Instamart – Business Intelligence & Operations Analysis

> **Note:** This project uses synthetically generated data for learning purposes. It is not affiliated with Swiggy and does not reflect actual business figures.

## Project Overview

This project presents an end to end Business Intelligence analysis of Swiggy Instamart using Microsoft Power BI. The objective is to analyse sales performance, customer purchasing behaviour, product profitability and store level operational efficiency to identify business trends and opportunities for improvement.

The interactive dashboard transforms transactional and operational data into meaningful business insights, helping decision-makers understand revenue performance, customer behaviour, profitability and delivery operations.

## Business Problem

In a quick commerce business, monitoring sales performance alone is not sufficient to understand overall business health. Businesses must also evaluate customer purchasing patterns, product profitability, store performance and delivery efficiency.

This project addresses the need for a consolidated analytical view of these business functions by examining order transactions, product level sales, customer information and store operations.

## Business Objectives

- Analyse overall sales and order performance.
- Identify high performing product categories and products.
- Understand customer purchasing behaviour and membership patterns.
- Evaluate gross profit and contribution profitability.
- Compare revenue and operational performance across stores.
- Monitor delivery efficiency and Service Level Agreement (SLA) compliance.
- Identify operational challenges such as delivery delays and stockout cancellations.
- Develop data driven business recommendations.

## Business Questions

### 1. Sales & Revenue Analysis
- What is the total revenue and order volume?
- Which product categories generate the highest revenue?
- Which products contribute the most to sales?
- How does revenue change over time?
- Which stores generate the highest revenue?

### 2. Customer Analytics
- How many customers and active customers are recorded?
- How do membership and non membership customers contribute to orders?
- What is the average order value?
- Which payment methods are most commonly used?
- How does purchasing behaviour vary across time slots?

### 3. Profitability Analysis
- What are the gross profit and contribution profit?
- Which product categories generate the highest gross profit?
- Which stores have the highest contribution profit?
- Which stores generate the highest contribution profit per delivered order?

### 4. Store & Operations Analysis
- Which stores handle the highest order volumes?
- What is the average delivery time across zones?
- What percentage of delivered orders meet SLA targets?
- Which stores experience the highest number of SLA breaches?
- How many orders are cancelled due to stockouts?
- How do weather and surge conditions relate to delivery performance?

## Dashboard Pages

The Power BI report consists of five pages:

### 1. Swiggy Instamart Analysis
Project introduction page with navigation to the main analytical sections.

### 2. Executive Overview
Provides a consolidated view of business performance through key performance indicators and visualisations.

Key metrics include:
- Total Revenue
- Total Orders
- Delivered Orders
- Average Order Value
- Contribution Profit
- Contribution Margin

Also includes revenue trends, category level performance, order status distribution and store level revenue comparisons.

### 3. Sales & Customer Analytics
Focuses on sales performance, product profitability and customer purchasing behaviour.

Key analysis includes:
- Customer and active customer metrics
- Total items sold
- Average items per order
- Gross profit and contribution profit
- Customer membership distribution
- Orders by zone and payment method
- Revenue by product and category
- Orders by time slot

### 4. Store & Operations
Evaluates store level performance and operational efficiency.

Key analysis includes:
- Average delivery time by zone
- Store location analysis
- SLA compliance and breaches
- SLA compliance % by store
- SLA breached orders by weather
- Customer ratings
- Cancelled orders
- Stockout cancellations
- Store level SLA performance

### 5. Insights
Highlights important findings from the analysis and translates them into potential business actions.

## Dataset Description

The project uses an Excel workbook containing six interconnected tables.

| Table | Description |
|---|---|
| Orders | Order transactions, order status, delivery details, payment methods and profitability measures |
| Order Items | Product-level order quantities, selling prices, discounts, costs and gross profit |
| Products | Product names, categories, brands, MRP and base cost |
| Stores | Store names, zones, locations, capacity and rider information |
| Customers | Customer membership, age group, gender and home store |
| Date | Calendar information, month, quarter, weekday, season, weather and event tags |

### Dataset Scope

- Reporting period: January 2025 – December 2025
- Orders: 20,198
- Order Items: 56,954
- Products: 424
- Stores: 12
- Customers: 6,000
- Date records: 365

## Key Performance Indicators (KPIs)

| KPI | Purpose |
|---|---|
| Total Revenue | Measures overall sales performance |
| Total Orders | Measures order volume |
| Delivered Orders | Measures successfully delivered orders |
| Average Order Value (AOV) | Measures average order value |
| Gross Profit | Evaluates product level profitability |
| Contribution Profit | Evaluates contribution after relevant costs |
| Contribution Margin | Measures contribution profit relative to revenue |
| SLA Compliance | Measures delivery performance against SLA targets |
| Average Delivery Time | Evaluates delivery efficiency |
| Customer Rating | Provides an overview of customer feedback |

## Key Business Findings

The following findings represent the reported results for the analysed dataset. Figures may change when report filters or slicers are applied.

### Overall Business Performance

| Metric | Result |
|---|---:|
| Total Revenue | ₹1.16 Crore |
| Total Orders | 20,198 |
| Delivered Orders | 19,700 |
| Average Order Value | ₹587.68 |
| Gross Profit | ₹16,91,243 |
| Contribution Profit | ₹7,93,558 |
| Contribution Margin | 6.85% |

### Store Performance

- Koramangala Hub recorded the highest revenue of approximately ₹16.72 lakh.
- Koramangala Hub also recorded the highest contribution profit of approximately ₹1.32 lakh.
- Indiranagar Pod achieved the highest contribution profit per delivered order at ₹58.40.
- HSR Sector 2 Pod recorded the highest order volume with 2,582 orders.
- Yelahanka New Town recorded the lowest revenue at approximately ₹2.78 lakh.

### Delivery & Operational Performance

- Overall SLA compliance was 84.99%.
- A total of 16,744 delivered orders met their SLA targets.
- 2,956 delivered orders experienced SLA breaches.
- Whitefield recorded the highest number of SLA breaches, with 432.
- Koramangala Hub recorded the highest SLA compliance at 91.24%.
- Yelahanka New Town recorded the lowest SLA compliance at 69.28%.
- SLA compliance was 86.9% with no rain, 84.2% in light rain and 76.8% in heavy rain.
- There were 142 stockout-related cancellations.
- The average customer rating was 4.53 out of 5.

## Business Recommendations

Based on the findings, the following actions could be considered:

1. **Improve delivery efficiency:** Investigate stores with higher SLA breaches and review delivery resource allocation during peak demand periods.

2. **Strengthen inventory management:** Monitor stock availability and identify products contributing to stockout related cancellations.

3. **Improve store-level profitability:** Evaluate contribution profit per delivered order rather than relying only on total revenue to assess store performance.

4. **Focus on customer retention:** Analyse membership purchasing behaviour and identify opportunities to improve repeat purchases.

5. **Optimise product strategy:** Identify products and categories that contribute significantly to revenue and gross profit.

6. **Monitor operational performance:** Regularly track delivery time, SLA compliance, cancellations and customer ratings to identify areas requiring improvement.

## Tools & Technologies

- **Microsoft Power BI:** Dashboard development and business intelligence visualisation.
- **Microsoft Excel:** Dataset storage and source data management.
- **Power Query:** Data preparation and transformation.
- **DAX:** Measures and KPI calculations.

## Repository Structure

```text
Swiggy-Instamart-Business-Analysis/
│
├── README.md
│
├── Instamart.pbix
│
├── Swiggy_Instamart.xlsx
│
├── Swiggy_Instamart_Business_Case_Study.pdf
│
└── Screenshots/
    ├── Executive_Overview.png
    ├── Sales_Customer_Analytics.png
    ├── Store_Operations.png
    └── Key_Insights.png
```

## How to Access the Project

1. Clone or download this GitHub repository.
2. Download the `Instamart.pbix` file.
3. Open the file using Microsoft Power BI Desktop.
4. The report opens with its data already loaded, so no data source setup is needed to view it. To refresh the data, go to Home, then Transform data, and update the Excel file path to the location of `Swiggy_Instamart.xlsx` on your computer.
5. Explore the dashboard pages and interact with the available filters and slicers.

**Note:** Microsoft Power BI Desktop is required to open and interact with the PBIX report.

## Project Outcome

This project demonstrates the application of Business Intelligence techniques to evaluate sales performance, customer behaviour, profitability and store operations.

It highlights how data visualisation and analytical insights can support business decision-making, identify operational improvement opportunities and help management monitor key performance indicators.

---

**Project Category:** Business Intelligence | Business Analytics | Data Analytics

**Developed using:** Microsoft Power BI and Microsoft Excel

**Reporting Period:** January 2025 – December 2025