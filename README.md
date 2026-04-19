# supply-chain-logistics-dashboard-powerbi
Interactive Supply Chain &amp; Logistics Dashboard built using Power BI with star schema data modeling to analyze inventory, shipments, suppliers, and revenue performance.

# 📦Supply Chain & Logistics Dashboard (Power BI)

## Project Overview

This project presents an **end-to-end Supply Chain & Logistics Dashboard** developed using **Power BI** with a **star schema data model**.

The dashboard analyzes key logistics operations such as:

* Supplier Performance
* Inventory Stock
* Shipment Delays
* Revenue Performance
* Order Quantity
* Customer Deliveries

This project simulates a **Samsung Supply Chain system**, showcasing real-world logistics analytics.



## Project Objectives

* Monitor overall **supply chain performance**
* Analyze **supplier lead time**
* Track **inventory levels**
* Identify **shipment delays**
* Evaluate **revenue distribution**
* Improve logistics decision-making

## Tools & Technologies Used

* **Power BI** – Dashboard Development
* **Power Query** – Data Cleaning & Transformation
* **DAX** – KPI Measures
* **CSV Files** – Source Data
* **Star Schema Modeling** – Data Warehouse Design
* **GitHub** – Project Hosting


## Data Model Architecture

This project follows a **Star Schema Data Model** including:

### Dimension Tables:

* dim_Customer
* dim_Product
* dim_Supplier
* dim_Date
* dim_Facility

### Fact Tables:

* fact_Sales
* fact_Inventory
* fact_Production
* fact_Procurement
* fact_Shipment

Relationships were created between **dimension and fact tables** to ensure efficient data analysis.


## Dashboard Features

### Key Performance Indicators (KPIs)

* **Gross Revenue:** 186.86M
* **Total Revenue:** 176.95M
* **Profit:** 48.56M
* **Profit Margin:** 27.44%
* **Perfect Orders:** 75%
* **Total Shipments:** 8K

### Logistics Insights

The dashboard provides:

* Supplier Average Lead Time
* Inventory Stock Levels
* Shipment Delay Analysis
* Delivery Quantity Tracking
* Platform Revenue Comparison


### Inventory Analysis

* Inventory Value Tracking
* Product-wise Inventory Levels
* Safety Stock Monitoring

### Shipment Performance

* Carrier Delay Analysis
* Shipment Quantity Tracking
* Delivery Performance Monitoring


## DAX Measures Used

Example:

```
Total Revenue = SUM(fact_sales[revenue])

Profit = 
SUM(fact_sales[revenue]) 
- SUM(fact_sales[cost])

Profit Margin % = 
DIVIDE([Profit],[Total Revenue])
```

Additional measures:

* Average Lead Time
* Inventory Value
* Order Quantity
* Defect Rate
* Perfect Order %


## Key Business Insights

* Certain suppliers showed **higher lead times**, affecting delivery performance
* Inventory stock levels varied significantly across products
* Shipment delays were concentrated among specific carriers
* Revenue performance varied across distribution platforms
* Perfect order rate indicated operational efficiency


## How to Use This Project

1. Download the `.pbix` file
2. Open using **Power BI Desktop**
3. Refresh data if required
4. Explore dashboard insights


## Business Use Case

This dashboard can help:

* Supply Chain Managers
* Logistics Teams
* Operations Managers
* Business Analysts

to optimize supply chain efficiency and reduce operational delays.


## Skills Demonstrated

* Data Modeling (Star Schema)
* Data Cleaning (Power Query)
* DAX Calculations
* Dashboard Design
* KPI Development
* Logistics Analytics
* Business Intelligence



## Author

**Pradeep M**

Aspiring **Data Analyst | Supply Chain Analytics | Data Engineering**

Skills:

* Power BI
* SQL
* Python
* Data Modeling
* DAX
* Data Visualization

## ⭐ If You Like This Project

Give this repository a ⭐ on GitHub!

