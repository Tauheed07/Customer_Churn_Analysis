# Customer Churn Analysis & Customer Intelligence

## Overview

Customer churn is one of the most critical business challenges for subscription-based companies. This project analyzes customer demographics, subscription details, and support interactions to identify factors influencing churn and quantify its impact on revenue and customer lifetime value (CLTV).

Using **Python, SQL, PostgreSQL, and Power BI**, an end-to-end analytics pipeline was developed to clean data, engineer features, calculate churn-related KPIs, segment customers by risk level, and generate actionable business recommendations.

---

## Business Problem

In highly competitive subscription-based industries, retaining existing customers is often more cost-effective than acquiring new ones. The objective of this project was to:

* Identify customers at risk of churning.
* Understand key drivers behind customer attrition.
* Measure the revenue impact of churn.
* Segment customers based on churn risk.
* Recommend retention strategies to improve customer lifetime value.

---

## Tech Stack
* Python
* Pandas
* NumPy
* Matplotlib
* SQL
* PostgreSQL / SQLite
* Power BI

## Dataset Overview
The analysis combines data from three relational tables:

# Customer Data
* Customer ID
* Demographics
* Location
* Interests

# Subscription Data
* Subscription Type
* Contract Type
* Monthly Charges
* Customer Lifetime Value (CLTV)
* Churn Score
* Cancellation Information

# Support Data

* Complaints
* Escalations
* CSAT Score
* Customer Feedback

## Project Structure

Customer-Churn-Analysis/
│
├── data/
│   ├── db_customer.csv
│   ├── db_subscription.csv
│   └── db_support.csv
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_eda_analysis.ipynb
│   └── 04_customer_segmentation.ipynb
│
├── sql/
│   ├── data_extraction.sql
│   ├── churn_analysis.sql
│   ├── retention_analysis.sql
│   └── revenue_impact_analysis.sql
│
├── dashboard/
│   └── Customer_Churn_Dashboard.pbix
│
├── images/
│   ├── churn_overview.png
│   ├── churn_by_plan.png
│   ├── revenue_impact.png
│   └── customer_segmentation.png
│
├── presentation/
│   └── Churn_Analysis_Report.pdf
│
├── requirements.txt
└── README.md

## Project Workflow

SQL Database
      │
      ▼
Data Extraction (SQL + Python)
      │
      ▼
Data Cleaning & Validation
      │
      ▼
Feature Engineering
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Customer Segmentation
      │
      ▼
Churn & Revenue Analysis
      │
      ▼
Dashboard & Business Insights


## Data Preparation

### Data Cleaning

* Validated data types and column formats.
* Renamed columns for consistency.
* Handled missing and null values.
* Performed quality checks to ensure data integrity.

### Feature Engineering

Created business-focused metrics including:

* Customer Tenure
* Churn Indicators
* Retention Metrics
* Revenue-at-Risk Indicators
* Customer Aging Features

## Key KPIs Analyzed

* Churn Rate
* Retention Rate
* Average Revenue Per User (ARPU)
* Average Customer Tenure
* Revenue at Risk
* Escalation Rate
* Average Complaints per Customer
* Customer Lifetime Value (CLTV)


## Analysis Performed

### Customer Churn Analysis

Calculated overall churn and retention rates to measure customer attrition.

### Revenue Impact Analysis

Measured revenue loss and CLTV erosion associated with churned customers.

### Subscription Plan Analysis

Compared churn rates across subscription and contract types.

### Support Intelligence

Evaluated relationships between support escalations, complaints, CSAT scores, and churn.

### Customer Segmentation

Segmented customers into risk categories using churn scores and behavioral indicators.

### Geographic Analysis

Identified regions with elevated churn rates.

## Key Findings

### Churn Performance

* Overall Churn Rate: **28.6%**
* Retention Rate: **71.4%**

### Subscription Insights

* Monthly-plan customers exhibited a **55.6% churn rate**.
* Annual-plan customers exhibited an **8.3% churn rate**.

### Revenue Impact

* Revenue Loss Due to Churn: **18%**
* CLTV Lost: **2,047**
* Revenue at Risk identified among high-churn-risk customers.

### Customer Behavior

* Basic subscription plans contributed the largest share of churn.
* Support escalations were disproportionately concentrated among churned customers.

## Business Recommendations

### Improve Retention of High-Risk Customers

* Prioritize customers with medium and high churn scores.
* Develop targeted retention campaigns.

### Promote Annual Plans

* Encourage migration from monthly to annual contracts.
* Reduce churn exposure through longer-term commitments.

### Investigate High-Churn Regions

* Analyze operational or pricing issues in regions with elevated churn.

### Strengthen Customer Support

* Address escalation trends proactively.
* Improve customer satisfaction before churn risk increases.

### Focus on High-Value Customers

* Prioritize retention efforts based on CLTV and revenue contribution.

## Project Impact

This project demonstrates an end-to-end customer analytics workflow involving:

* SQL-Python data integration
* Data cleaning and feature engineering
* KPI development
* Customer segmentation
* Churn analysis
* Revenue impact assessment
* Business intelligence reporting

The insights generated enable organizations to proactively identify at-risk customers, reduce churn, and improve long-term revenue growth.

## Skills Demonstrated

* SQL Querying
* Python (Pandas, NumPy)
* Data Cleaning
* Feature Engineering
* Exploratory Data Analysis (EDA)
* Customer Segmentation
* Churn Analytics
* Business Intelligence
* KPI Development
* Data Visualization
* Revenue & CLTV Analysis
* Stakeholder Reporting
