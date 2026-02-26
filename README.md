
# Online Retail Executive Dashboard (Power BI)


This repository contains my full end-to-end **Business Intelligence project** built for the *Online Retail II (UCI)* dataset.  
It includes data preparation, data modelling, executive dashboard design, and cloud deployment using **Power BI Desktop** and **Power BI Service**.

---

## Project Structure

Online-Retail-PowerBI-Project/
|
│
├── OnlineRetailDashboard.pbix -> Power Bi report
|
├── ProcessEvidence.pdf -> Screenshots documenting what was done
|
└── README.md  -> Project documentation

---

## Project Summary
This project covers:
- Data preparation (Power Query)
- Data modeling (Star Schema)
- Executive dashboard design
- Publishing to Power BI Service 

## Project Overview

This BI project provides actionable insights into the **Online Retail II** dataset (UCI Machine Learning Repository), focusing on:

- Sales performance  
- Customer behaviour  
- Product profitability  
- Geographic sales patterns  
- Return behaviour (using negative Quantity logic)  
- Time-based trends  

An **executive-level dashboard** was designed to support strategic decision-making for retail operations.

--- 

## Business Questions Answered

1.	Which countries generate the highest revenue and order volume?
2.	Which products drive the most profit?
3.	What is the pattern of yearly sales?
4.	Which product gets returned the most and in which country?

--- 

## Tools & Technologies Used

- **Power BI Desktop**
- **Power BI Service (Cloud Publishing)**
- **Power Query (ETL)**
- **VS Code for README & Project Management**

---

## Star Schema plan

1.	Fact_InvoiceItems with columns, Country, Customer ID, Description, FlagQuantity, Invoice, InvoiceDate, NetRevenue, Price, Quantity, StockCode
2.	Dim_Product with columns, Description, StockCode
3.	Dim_Customer with column Customer ID
4.	Dim_Date with columns, Date, Year, Month, Month Name, Day Name, Quarter
5.	Dim_Geography with column Country

--- 

## Data Transformation (Power Query)

Power Query steps:

- Removed duplicates & null values  
- Converted InvoiceDate to **Date Only** (removed time component)  
- Cleaned text fields  
- Standardized data types  
- Created `NetRevenue` and applied Quantity-based return logic  
- Built a calendar table (Dim_Date)  
- Created relationships using foreign keys  

--- 

## Dashboard Features

### **KPIs**
- Total Revenue  
- Total Orders  
- Total Customers  
- **Units Returned (Sum of negative Quantity)**  

### **Visuals**
- Revenue by Country  
- Yearly Revenue Trend  
- Top 10 Products by Revenue
- Returns by Product  
- Returns by Country  

### **Interactivity**
- Slicers (Date, Country, Product, Customer)

---




