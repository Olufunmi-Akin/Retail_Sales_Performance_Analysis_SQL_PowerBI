# Sales Performance Analysis: F.M Stores

**Tools Used:** Microsoft Excel • SQL • Microsoft Power BI • GitHub 

### Project Objective

The Sales Performance Analysis project provides comprehensive insights into retail sales across *product, region, and time* for *F.M Stores*. By combining Excel, SQL, and Power BI, this analysis uncovers revenue trends, top-performing items, and regional growth opportunities to support data-driven inventory and sales decisions. 

### Data Source & Structure

The dataset was provided by the Sales Department of *F.M Stores* and contains transaction-level records across the following key fields: 

* *Identifiers:* OrderID, CustomerID
* *Product & Location:* Product, Region
* *Transaction Metrics:* OrderDate, QuantitySold, UnitPrice (and derived TotalSales)

### Tools Used

* *Microsoft Excel:* Data cleaning, duplicate removal, and exploratory pivot table reporting ([Download Cleaned Dataset](#))
* *SQL:* Querying product rankings, monthly revenue trends, top customers, and regional sales share
* *Microsoft Power BI:* DAX calculations and interactive dashboard visualization
* *GitHub:* Version control and portfolio documentation

### Scope of Analysis

* *Sales Overview:* Calculated total revenue and tracked monthly/yearly sales trends to identify seasonality and peak periods.
* *Top-Performing Products:* Ranked products by total revenue contribution to pinpoint high-demand items and underperforming inventory.
* *Regional Breakdown:* Evaluated revenue and transaction volume across regions to identify market leaders and growth opportunities.

### Methodology

1. *Data Cleaning & Preparation:* Removed duplicate transactions and engineered calculated columns (TotalSales, Month, Year) for time-series analysis.
2. *Exploratory Data Analysis (EDA):* Built Excel pivot tables and summary statistics to establish baseline KPIs across products and regions.
3. *SQL Analysis:* Executed targeted SQL queries to extract monthly revenue totals, top customers, and regional revenue percentages.
4. *Visualization & DAX:* Developed an interactive Power BI dashboard using custom DAX measures, bar charts, line charts, and dynamic slicers.
  
### Key Deliverables
#### A. Excel Report ([Download Pivot Table Report](https://onedrive.live.com/personal/281b96814f584b5c/_layouts/15/doc.aspx?resid=845e85eb-85f5-409c-a830-3496c8d93a31&cid=281b96814f584b5c&wdOrigin=MARKETING.FREE.GO-TO-EXCEL%2CAPPHOME-WEB.FILEBROWSER.RECENT&wdPreviousSession=c3b51228-c0e6-46b7-af95-0618f2293007&wdPreviousSessionSrc=AppHomeWeb&ct=1730741765374))
* Summarized transaction metrics using pivot tables and calculated KPIs
* Exploratory charts highlighting product and regional sales trends

#### B. SQL Queries

```sql

-- Preview dataset
SELECT * FROM SalesData;

-- 1. Retrieve the total sales for each product
SELECT Product, SUM(UnitPrice * Quantity) AS TotalSales 
FROM SalesData 
GROUP BY Product;

-- 2. Find the number of sales transactions in each region
SELECT Region, COUNT(*) AS NumberOfSales 
FROM SalesData 
GROUP BY Region;

-- 3. Find the highest-selling product by total sales value
SELECT Product, SUM(UnitPrice * Quantity) AS TotalSales 
FROM SalesData 
GROUP BY Product 
ORDER BY TotalSales DESC 
LIMIT 1;

-- 4. Calculate total revenue per product
SELECT Product, SUM(UnitPrice * Quantity) AS TotalRevenue 
FROM SalesData 
GROUP BY Product;

-- 5. Calculate monthly sales totals for 2024
SELECT MONTH(OrderDate) AS Month, SUM(UnitPrice * Quantity) AS MonthlySales 
FROM SalesData 
WHERE YEAR(OrderDate) = 2024 
GROUP BY MONTH(OrderDate) 
ORDER BY Month;

-- 6. Find the top 5 customers by total purchase amount
SELECT customer_id, SUM(UnitPrice * Quantity) AS TotalPurchase 
FROM SalesData 
GROUP BY customer_id 
ORDER BY TotalPurchase DESC 
LIMIT 5;

-- 7. Calculate the percentage of total sales contributed by each region
SELECT Region, 
       SUM(UnitPrice * Quantity) AS RegionalSales, 
       ROUND((SUM(UnitPrice * Quantity) / (SELECT SUM(UnitPrice * Quantity) FROM SalesData) * 100), 2) AS SalesPercentage 
FROM SalesData 
GROUP BY Region;

-- 8. Identify products with no sales in the last quarter (June – August 2024)
SELECT DISTINCT Product 
FROM SalesData 
WHERE Product NOT IN (
    SELECT DISTINCT Product 
    FROM SalesData 
    WHERE OrderDate BETWEEN '2024-06-01' AND '2024-08-31'
);

```
  
#### C. Interactive Power BI Dashboard

Interactive dashboard featuring dynamic filters and slicers across sales trends, product rankings, and regional performance: 

* **Sales Overview**
   
![image](https://github.com/user-attachments/assets/441123ea-3fe8-41b6-a1a8-3780405aca4c)

![image](https://github.com/user-attachments/assets/5e81105a-818f-440b-a6ad-de81cf6e350f)

![image](https://github.com/user-attachments/assets/d6054c4a-4f08-40e8-b0b9-63336180958f)

* **Top Products**

![image](https://github.com/user-attachments/assets/c851d21c-0fce-4c21-a29c-b9acf316089c)

![image](https://github.com/user-attachments/assets/52268455-b7c1-4668-b404-03dbf90d15a2)

![image](https://github.com/user-attachments/assets/891d9062-c7c6-4c98-b550-154e0672e57a)

* **Regional Breakdowns**

![image](https://github.com/user-attachments/assets/960d9911-a9fc-4398-8625-8262801b0c04)

![image](https://github.com/user-attachments/assets/80f19360-3a63-432c-b470-afe205bf6f8b)

![image](https://github.com/user-attachments/assets/a0812091-252d-4d46-8e31-f4dd871297ea)

**Dashboard Highlight — Key Visuals**

![image](https://github.com/user-attachments/assets/b02f135e-a491-4e98-8ad2-d4a34609c615)

### Key Findings

* *Sales Trends Over Time:* Revenue fluctuated noticeably throughout the year—dipping in January, surging to an *annual peak in February*, and dropping again in March before stabilizing at moderate levels.
* *Top-Performing Products:* *Shoes, Shirts, Hats, and Gloves* consistently drove the highest revenue, with *Shoes* ranking #1 overall, while *Jackets and Socks* trailed behind.
* *Regional Sales Distribution:* Revenue varied significantly across the four regions—the *South region* generated the highest sales share, while the *North and West regions* underperformed.

### Actionable Recommendations

1. *Optimize Inventory & Merchandising:* Prioritize stock availability for high-demand items (*Shoes, Shirts, Hats, Gloves) and launch targeted bundle or discount campaigns to boost **Jackets and Socks*.
2. *Replicate Regional Best Practices:* Audit sales strategies in the top-performing *South region* and adapt successful tactics to stimulate growth in the *North and West regions*.
3. *Capitalize on Peak Seasonality:* Align promotional campaigns and inventory build-up ahead of *February* peak demand, while introducing targeted retention offers during slower months like January and March.
4. *Launch Regional Loyalty Incentives:* Introduce repeat-buyer rewards in high-performing territories to protect core revenue and increase customer lifetime value.

### Conclusion

This analysis establishes a repeatable framework for monitoring sales performance at F.M Stores—providing leadership with clear visibility into product demand, seasonal momentum, and regional growth opportunities.
