# Adidas US Sales Analytics Dashboard

A comprehensive Power BI dashboard project designed to analyze Adidas US sales data and transform raw transactional records into actionable business insights through interactive visualizations, KPI tracking, and profitability analysis.

---

# Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Business Objective](#business-objective)
- [Target Audience](#target-audience)
- [Tools & Technologies](#tools--technologies)
- [Dataset Information](#dataset-information)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Data Model](#data-model)
- [Dashboard Pages](#dashboard-pages)
- [Core DAX Measures](#core-dax-measures)
- [Dashboard Features](#dashboard-features)
- [Key Business Insights](#key-business-insights)
- [Recommendations](#recommendations)
- [Project Deliverables](#project-deliverables)
- [Repository Structure](#repository-structure)
- [Future Enhancements](#future-enhancements)
- [Author](#author)
- [License](#license)

---

# Project Overview

The Adidas US Sales Analytics Dashboard is an end-to-end Power BI analytics project developed to provide a centralized, data-driven view of Adidas US sales performance.

The project transforms raw historical sales data into a structured analytical model using:
- Power Query
- Star Schema Modeling
- DAX Measures
- Interactive Power BI Visualizations

The dashboard enables users to analyze:
- Revenue performance
- Profitability trends
- Product contribution
- Retailer performance
- Regional sales distribution
- Discount impact on margins

The dashboard is optimized for performance and designed to support strategic business decision-making.

---

# Business Problem

Raw Adidas US sales data existed in a transactional format, making it difficult to extract meaningful business insights efficiently.

Key challenges included:
- Lack of centralized sales and profitability reporting
- Difficulty comparing performance across regions and products
- Limited visibility into retailer contribution
- Poor understanding of discount impact on profit margin
- Inability to identify high-performing and low-performing products and regions
- Limited analytical reporting for executive decision-making

This project addresses these challenges by building a fully interactive Power BI dashboard solution.

---

# Business Objective

The primary objectives of this project are to:

- Monitor overall business performance
- Measure revenue and profitability trends
- Analyze product-level sales contribution
- Compare regional performance
- Evaluate retailer effectiveness
- Identify profit leakage caused by discounts
- Support pricing optimization strategies
- Deliver actionable business insights through visualization

---

# Target Audience

- Executives and Senior Management
- Business Analysts
- Sales & Marketing Teams
- Regional Managers
- Product Managers

---

# Tools & Technologies

| Category | Tools Used |
|---|---|
| Visualization | Power BI |
| Data Transformation | Power Query |
| Data Modeling | Star Schema |
| Calculations | DAX |
| Data Source | Excel / CSV |
| Documentation | BRD & FRD |

---

# Dataset Information

## Dataset Characteristics

The dataset contains:
- Historical sales transactions
- Product information
- Retailer details
- Geographic data
- Pricing and discount information
- Cost and profit metrics
- Sales channel information

---

# Data Cleaning & Preparation

Data preparation was performed using Power Query.

## Cleaning Steps Performed

- Removed duplicate records
- Handled missing values
- Standardized data types
- Trimmed extra spaces
- Created calculated columns
- Normalized the dataset
- Built fact and dimension tables
- Implemented star schema relationships

---

# Data Model

## Star Schema Architecture

### Fact Table
- Fact_Sales

### Dimension Tables
- Dim_Date
- Dim_Product
- Dim_Geography
- Dim_Retailer
- Dim_Sales_Channel

---

# Dashboard Pages

## 1. Executive Overview
- Total Net Sales
- Total Profit
- Total Units Sold
- Profit Margin %
- Monthly Sales Trend
- Product-wise Sales Analysis
- Retailer Contribution Analysis

## 2. Product Performance Analysis
- Product-level profitability analysis
- Avg Revenue per Unit
- Avg Discount %
- Units Sold by Retailer
- Discount Amount by Product

## 3. Geographical Analysis
- Region-wise sales and profit
- Profit by State
- City-Level Unit Sales
- Regional Contribution Analysis

## 4. Discount & Profitability Analysis
- Total Discount Amount
- Avg Discount %
- Discount-to-Sales %
- Discounted Profit Margin %
- Profit Trend by Discount Percentage

---

# Core DAX Measures

```DAX
Total Net Sales
Total Profit
Profit Margin %
Avg Revenue per Unit
Avg Discount %
Discount to Sales %
Discounted Profit Margin %
Total Discount Amount
Top Region Contribution %
Total Units Sold
```

---

# Dashboard Features

- Interactive slicers
- Cross-filtering
- Drill-down analysis
- Dynamic KPI recalculation
- Multi-page navigation

---

# Key Business Insights

- Footwear products generated the highest sales and profit
- Discounts directly impacted profitability
- Regional performance varied significantly
- Revenue concentration existed among a limited number of retailers

---

# Recommendations

## Pricing Strategy
- Reduce unnecessary discounts
- Apply targeted promotional campaigns

## Product Strategy
- Focus on high-margin footwear products
- Re-evaluate low-profit apparel categories

## Regional Strategy
- Expand in high-performing regions
- Improve sales in weaker territories

---

# Project Deliverables

- Business Requirements Document (BRD)
- Functional Requirements Document (FRD)
- Power BI Dashboard
- Star Schema Data Model
- DAX Measures
- Analytical Reports

---

# Repository Structure

```bash
Adidas-US-Sales-Analytics
│
├── Dataset
├── Dashboard Screenshots
├── Documentation
├── Adidas Dashboard.pbix
├── README.md
└── Images
```

---

# Future Enhancements

- Forecasting and predictive analytics
- Real-time data integration
- Customer segmentation analysis
- AI-driven insights

---

# Author

## Mohammed Nihal

Data Analytics Intern

### Skills
- Power BI
- SQL
- Excel
- DAX
- Data Visualization
- Data Analytics

---

# License

This project is intended for educational, learning, and portfolio purposes.
