# Coffee Sales Analysis

## 1. Project Overview

This project focuses on analyzing coffee sales data to evaluate sales performance, identify customer purchasing patterns, and uncover business insights across different coffee products and geographical markets.

The analysis was conducted entirely using Microsoft Excel, involving data preparation, data transformation, Pivot Tables, Pivot Charts, and an interactive dashboard.

The objective is to transform raw sales data into meaningful insights that can support business decision-making and improve sales performance.

## 2. Business Problem

Understanding sales performance is essential for businesses to identify profitable markets, monitor product performance, and maintain strong customer relationships.

However, without proper analysis, it can be difficult to identify sales trends over time, determine which countries generate the highest revenue, and understand customer purchasing behavior.

This project addresses these challenges by analyzing coffee sales data to identify key performance patterns and provide actionable business recommendations.

## 3. Project Objectives

- Analyze overall coffee sales performance over time.
- Identify sales trends across different coffee types.
- Compare sales performance across geographical markets.
- Identify the top five customers based on sales.
- Explore sales performance based on roast types and product sizes.
- Examine customer purchasing patterns based on loyalty card status.
- Develop actionable recommendations to support business growth.

## 4. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data preparation and analysis |
| XLOOKUP | Retrieving customer information |
| INDEX & MATCH | Retrieving product information |
| IF Function | Standardizing product categories |
| Pivot Tables | Data aggregation and summarization |
| Pivot Charts | Sales data visualization |
| Slicers & Timeline | Interactive dashboard filtering |

## 5. Dataset Description

The project uses a coffee sales dataset consisting of three main data tables:

**Orders**
- Order ID
- Order Date
- Customer ID
- Product ID
- Quantity

**Customers**
- Customer ID
- Customer Name
- Email
- Phone Number
- Country
- Loyalty Card Status

**Products**
- Product ID
- Coffee Type
- Roast Type
- Size
- Unit Price

The dataset contains coffee sales transactions across multiple countries, coffee varieties, roast types, and product sizes.

Customer information displayed in the public portfolio workbook has been anonymized to protect privacy.

## 6. Data Preparation and Transformation

Data preparation and transformation were performed using Microsoft Excel to integrate information from multiple datasets and prepare the data for analysis.

Key activities included:

- Reviewing the structure and consistency of the Orders, Customers, and Products datasets.
- Using XLOOKUP to retrieve customer information, including customer names, email addresses, country, and loyalty card status.
- Applying INDEX and MATCH functions to retrieve product attributes based on Product ID.
- Standardizing coffee type abbreviations into their full names (Arabica, Excelsa, Liberica, and Robusta).
- Standardizing roast type abbreviations into their full names (Light, Medium, and Dark).
- Creating a calculated Sales column by multiplying Quantity by Unit Price.
- Preparing the enriched dataset for Pivot Table analysis and dashboard development.

## 7. Data Analysis

Pivot Tables and Pivot Charts were used to explore coffee sales performance through several analytical areas.

**1. Total Sales Over Time**

Analyzed sales trends across four coffee types:
- Arabica
- Excelsa
- Liberica
- Robusta

**2. Sales by Country**

Compared sales performance across geographical markets to identify the countries contributing the highest sales.

**3. Top 5 Customers by Sales**

Identified the five customers contributing the highest sales based on their purchasing activity.

**4. Coffee Product Analysis**

Explored sales performance across different roast types and product sizes.

**5. Customer Loyalty Analysis**

Included loyalty card status as an interactive dashboard filter to support further exploration of customer purchasing patterns.

## 8. Dashboard Preview

### Coffee Sales Dashboard

![Coffee Sales Dashboard](Images/Coffee_Sales_Analysis_Dashboard.png)

The interactive dashboard provides an overview of coffee sales performance through three main visualizations:

- **Total Sales Over Time:** Tracks sales trends across different coffee types.
- **Sales by Country:** Compares sales contributions across geographical markets.
- **Top 5 Customers by Sales:** Highlights the highest-value customers based on sales.

**Interactive Filters:**
- Order Date (Timeline)
- Roast Type
- Product Size
- Loyalty Card Status

These filters allow users to explore sales performance across different periods, product categories, and customer segments.

## 9. Key Business Insights

Based on the dashboard findings:

**1. Sales by Country**

The United States recorded the highest sales at approximately $35,639, followed by Ireland at $6,697 and the United Kingdom at $2,799.

This indicates that the United States is the largest sales market among the countries displayed in the dashboard.

**2. Top Customer Contribution**

The top five customers recorded individual sales values ranging from approximately $278 to $317.

These customers represent valuable purchasing segments that may provide opportunities for customer retention and engagement strategies.

**3. Sales Trends Across Coffee Types**

The dashboard shows fluctuations in sales across Arabica, Excelsa, Liberica, and Robusta throughout the analyzed period.

Monitoring these trends can help the business understand changes in product demand over time.

**4. Customer and Product Segmentation**

The interactive filters for roast type, product size, and loyalty card status provide opportunities to examine how sales performance varies across different product and customer segments.

## 10. Business Recommendations

Based on the analysis, the following recommendations are proposed:

**1. Strengthen the Largest Sales Market**

Prioritize the United States market by maintaining product availability, evaluating customer demand, and exploring opportunities to increase sales.

**2. Improve Customer Retention**

Develop customer engagement and retention initiatives for high-value customers through loyalty programs, personalized promotions, and targeted marketing campaigns.

**3. Monitor Coffee Product Performance**

Regularly monitor sales trends across different coffee types to identify changes in demand and support inventory planning.

**4. Evaluate Product Preferences**

Use roast type and product size filters to investigate customer preferences and identify potential opportunities for product bundling and targeted promotions.

**5. Enhance Loyalty Programs**

Further analyze purchasing patterns between loyalty card and non-loyalty card customers to evaluate opportunities for improving customer engagement and loyalty program participation.

## 11. Repository Structure

```text
Coffee-Sales-Analysis/
│
├── Excel/
│   └── Coffee_Sales_Analysis.xlsx
│
├── Images/
│   └── Coffee_Sales_Dashboard.png
│
└── README.md
```

## Conclusion

This project demonstrates how Microsoft Excel can be used to transform raw coffee sales data into meaningful business insights.

Through data preparation, data transformation, Pivot Table analysis, and interactive visualization, the project provides a clearer understanding of sales performance, geographical markets, and customer purchasing patterns.

The findings and recommendations offer a foundation for improving sales monitoring, customer engagement, and business decision-making.
