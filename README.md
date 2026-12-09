# Zomato Restaurant Analysis

## Objective
Analyze Zomato restaurant data using SQL, Excel, Power BI and Tableau to understand how restaurants are spread across countries and cities, and how ratings, pricing, cuisines and services (table booking and online delivery) vary.

## Dataset
9,551 restaurants across 15 countries and 141 cities, including location, cuisines, cost for two, price range, rating, votes, table booking, online delivery and opening date.

## Tools
SQL (MySQL), Excel, Power BI, Tableau

## What I Did
- Created a Countries lookup table and joined it to the restaurant data with a foreign key.
- Engineered new fields in SQL: currency symbol, average price bucket, rating stars, and year, month, weekday, financial month and financial quarter.
- Wrote about 20 SQL queries using joins, CASE logic, window functions and date transformations.
- Built pivot tables and charts in Excel, and interactive dashboards in Power BI and Tableau.

## Questions Answered
1. How many restaurants are there in each country and city?
2. How many restaurants opened each year, quarter, month, weekday and financial quarter?
3. What is the spread of restaurants by average price bucket?
4. Which cities and cuisines have the most restaurants?
5. What share of restaurants offer table booking and online delivery?
6. How are ratings distributed, and what is the average rating?
7. What is the average cost for two by currency?

## Key Findings
- About 91% of restaurants (8,652) are in India; the United States is next with 434.
- Only 12% of restaurants offer table booking and 26% offer online delivery.
- Restaurants with online delivery rate higher on average (3.29 vs 2.75).
- Average rating rises with price range, from 2.38 at the lowest range to 3.84 at the highest.
- North Indian is the most common cuisine, offered by 3,960 restaurants.

## Data Notes
- 1,094 restaurants have zero votes and a rating of 1.0, which looks like a placeholder for unrated restaurants. The average rating is 2.89 with them and 3.14 without them.

## Dashboard Preview
![Excel Dashboard](zomato-excel-dashboard.png)
![Power BI - Geographic Analysis](zomato-powerbi-1-geographic-analysis.png)
![Power BI - Sales Analysis](zomato-powerbi-2-sales-analysis.png)
![Tableau Dashboard](zomato-tableau-dashboard.png)

## Files
- Zomato SQL file: database setup, derived columns and analysis queries
- Excel workbook: pivot tables and dashboard
- Power BI (.pbix) file: 2-page dashboard
- Tableau (.twbx) file: dashboard
- Power BI (.pbix) file: 2-page dashboard
- Tableau (.twbx) file: dashboard
