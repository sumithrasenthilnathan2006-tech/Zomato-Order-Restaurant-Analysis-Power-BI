# Zomato Order & Restaurant Analysis Using Power BI

## Project Overview
This project focuses on analysing Zomato restaurant and order data using MySQL, Excel, and Power BI.

The project explores restaurant performance, city-wise order patterns, revenue distribution, customer ratings, and sales trends through data cleaning, SQL processing, data modelling, DAX calculations, and interactive dashboard development.

**Submitted by:** Sumithra S  
**Course:** Business Analytics  
**Domain:** Food & Beverage, Business Analytics

## Problem Statement
Zomato restaurant and order data contains information about restaurants, customers, orders, pricing, ratings, and locations. Analysing this data manually makes it difficult to identify important business patterns.

This project uses SQL and Power BI to understand restaurant performance, customer ordering patterns, pricing impact, location-based demand, and revenue trends.

## Project Objectives
- Clean and transform restaurant and order data.
- Analyse the number of restaurants across cities.
- Understand city-wise order distribution.
- Analyse order amount trends over time.
- Study the relationship between total ratings and average ratings.
- Identify the top 5 restaurants by total sales.
- Analyse revenue contribution by area.
- Understand order density across cities.
- Calculate Total Revenue and Average Order Value.
- Create an interactive Power BI dashboard.

## Dataset Description
The project uses two datasets:

**1. Zomato Restaurants**
- Restaurant ID
- Restaurant Name
- City
- Area
- Cuisine
- Average Rating
- Total Ratings
- Price Range
- Delivery Availability

**2. Zomato Orders**
- Order ID
- Restaurant ID
- Customer ID
- Order Date
- Order Time
- Delivery Time
- Total Cost
- Item Count
- Payment Method
- Customer Rating

Restaurant_ID was used to connect restaurant information with order information.

## Tools & Technologies
- MySQL – Data import, cleaning, transformation, and SQL analysis
- Excel – Data storage and export
- Power Query – Data cleaning and type transformation
- Power BI – Data modelling, visualization, and dashboard creation
- DAX – KPI calculations

## Data Cleaning & Data Modelling
- Imported restaurant and order datasets into MySQL.
- Checked duplicate records and NULL values.
- Performed SQL aggregation and grouping operations.
- Joined restaurant and order tables using Restaurant_ID.
- Exported transformed data to Excel.
- Imported the data into Power BI and created the relationship using Restaurant_ID.

## DAX Measures
**Total Revenue:** Calculates the total revenue generated from all orders.

**Average Order Value (AOV):** Calculates the average amount spent per order.

## Power BI Dashboard Analysis
The dashboard includes the following visualizations:

1. Number of Restaurants per City
2. Percentage of Orders by City
3. Order Amount Trends Over Time
4. Correlation of Total Ratings and Average Rating
5. Top 5 Restaurants by Total Sales
6. Revenue Contribution by Area
7. Order Density by City
8. Total Revenue KPI
9. Average Order Value KPI
10. Restaurant-Wise Sales Summary

## Key Business Insights
- Mumbai has the highest number of restaurants and the highest order volume.
- Chennai has the lowest order volume among the five cities analysed.
- Area_A contributes the highest revenue.
- Area_E contributes the lowest revenue.
- Average Order Value is relatively similar across different areas.
- Order volume is a major factor affecting area-wise revenue.
- The top 5 restaurant analysis identifies the highest sales contributors.

## KPI Results
- **Total Revenue:** ₹42.79K
- **Average Order Value:** ₹950.88

## Business Recommendations
- Focus on high-demand cities such as Mumbai and Bangalore.
- Explore opportunities to improve order volumes in Chennai.
- Give more attention to high-revenue areas.
- Study the performance of high-performing restaurants.
- Identify opportunities to improve lower-revenue areas.
- Monitor customer ratings and restaurant performance.
- Track Total Revenue and Average Order Value regularly.

## Project Outcome
This project demonstrates the use of MySQL, Excel, and Power BI for data cleaning, data modelling, DAX calculations, business analysis, and interactive dashboard development.

The dashboard provides insights into restaurant performance, city-wise orders, area-wise revenue, ratings, sales trends, and key business KPIs to support data-driven decision-making.
