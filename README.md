Customer Churn Analysis Dashboard – Power BI
Project Overview

Customer churn is one of the most critical challenges faced by subscription-based businesses. Understanding why customers leave a service helps organizations improve customer retention strategies, reduce revenue loss, and enhance customer satisfaction.

This project focuses on analyzing customer churn data using Microsoft Power BI. The dashboard provides an interactive platform for exploring customer behavior, identifying patterns associated with churn, and gaining insights that support data-driven decision-making.

The analysis includes demographic factors, service usage patterns, contract types, and billing details to identify key drivers behind customer churn.

By leveraging Power BI’s data modeling and visualization capabilities, this project transforms raw data into meaningful insights that help businesses proactively address customer retention.

Business Problem

Customer churn leads to significant revenue loss and increased acquisition costs. Businesses need to understand:

Which customers are most likely to churn

What factors influence customer attrition

How service usage and billing patterns affect churn behavior

Without proper analysis, companies struggle to implement effective retention strategies.

This project aims to answer these questions through data visualization and analysis.

Project Objectives

The primary objectives of this project are:

Analyze historical customer data to identify churn trends

Understand customer demographics and their influence on churn

Evaluate service usage patterns among churned customers

Identify high-risk customer segments

Create an interactive dashboard for business stakeholders

Provide insights that can help improve customer retention strategies

Tools and Technologies

The following tools were used in this project:

Microsoft Power BI

Data modeling

Interactive dashboard development

Data visualization

DAX (Data Analysis Expressions)

Calculated measures

KPIs and metrics

Data Transformation

Data cleaning

Data type correction

Handling missing values

Dataset Description

The dataset contains customer information from a telecom company and includes various attributes related to customer demographics, services, and billing.

Key Attributes
Column	Description
CustomerID	Unique identifier for each customer
Gender	Customer gender
SeniorCitizen	Indicates whether the customer is a senior citizen
Tenure	Number of months the customer has stayed with the company
PhoneService	Whether the customer has phone service
InternetService	Type of internet service used
Contract	Customer contract type
PaymentMethod	Payment method used
MonthlyCharges	Monthly subscription charges
TotalCharges	Total amount charged to the customer
Churn	Indicates whether the customer left the service
Data Processing and Transformation

Before creating visualizations, several preprocessing steps were performed:

Imported dataset into Power BI

Cleaned missing or inconsistent values

Converted data types for numerical analysis

Created calculated columns and measures using DAX

Built relationships between tables where required

These steps ensured accurate and efficient data analysis.

Dashboard Features
1. Churn Overview

Provides a high-level summary of churn metrics including:

Total number of customers

Total churned customers

Active customers

Overall churn rate

These KPIs help stakeholders quickly understand the scale of churn.

2. Customer Demographics Analysis

This section analyzes churn behavior based on demographic attributes such as:

Gender

Senior citizen status

Customer tenure

This helps identify customer groups that are more likely to churn.

3. Contract Type Analysis

Customers with different contract types show different churn behaviors.

The dashboard compares churn across:

Month-to-month contracts

One-year contracts

Two-year contracts

This analysis reveals how contract commitments affect retention.

4. Service Usage Analysis

This section explores how various services impact churn, including:

Internet service type

Phone services

Additional features such as online security or streaming services

It helps determine whether certain service combinations influence churn rates.

5. Billing and Revenue Insights

Financial attributes play a crucial role in customer decisions.

The dashboard analyzes:

Monthly charges

Total charges

Revenue impact due to churn

This provides insights into potential revenue loss.

6. Interactive Filters and Slicers

The dashboard includes interactive elements allowing users to filter data based on:

Contract type

Internet service

Customer demographics

Payment method

These filters allow users to explore the data dynamically.

Key Insights from the Analysis

The analysis revealed several important patterns:

Customers with month-to-month contracts have the highest churn rate.

Customers with shorter tenure are more likely to churn.

Higher monthly charges are often associated with higher churn probability.

Customers using fiber optic internet services tend to churn more frequently compared to other service types.

These insights can guide targeted retention strategies.

Project Workflow

The project was completed in the following stages:

Data Collection

Obtained customer churn dataset

Data Cleaning

Removed inconsistencies

Handled missing values

Data Modeling

Built relationships

Created calculated fields

Data Visualization

Designed dashboards

Added interactive components

Insight Generation

Identified churn patterns

Interpreted results

How to Run the Project

To explore this project:

Download the .pbix file from the repository.

Install Microsoft Power BI Desktop.

Open the .pbix file.

Interact with the dashboard using slicers and filters.

Future Improvements

Possible enhancements for this project include:

Implementing machine learning models for churn prediction

Integrating Python or R scripts for advanced analytics

Adding customer segmentation analysis

Building predictive dashboards

Connecting the dashboard to live databases

Project Structure
Customer-Churn-Analysis
│
├── Customer Churn Dashboard.pbix
├── Dataset
│   └── churn_dataset.csv
├── Screenshots
│   └── dashboard_preview.png
└── README.md
Conclusion

This project demonstrates how Power BI can be used to analyze customer churn and uncover valuable business insights. By transforming raw customer data into interactive visualizations, organizations can better understand customer behavior and take proactive steps to improve retention.

Author

Nampelli Gangothri

Aspiring Data Analyst | Power BI Developer
