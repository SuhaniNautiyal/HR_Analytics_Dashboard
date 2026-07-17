# HR Analytics Dashboard

An end-to-end HR analytics project built using **SQL Server** and **Power BI** to analyze employee attrition, workforce demographics, compensation, and job satisfaction. The project demonstrates data cleaning, validation, SQL-based data transformation, reusable reporting views, and interactive dashboard development for HR decision-making.

---

## Project Overview

Employee attrition has a direct impact on organizational performance and recruitment costs. This project analyzes HR data to identify factors influencing employee turnover and provides actionable insights through an interactive Power BI dashboard.

The workflow includes:

- Database creation in SQL Server
- Data import and validation
- Data cleaning and duplicate removal
- SQL view creation for reporting
- Power BI dashboard development
- Business insight generation

---

## Dataset

- **Source:** IBM HR Analytics Employee Attrition Dataset (Kaggle)
- **Records:** 1,470 Employees
- **Attributes:** 38 Columns

The dataset includes:

- Employee Demographics
- Department
- Job Role
- Monthly Income
- Attrition Status
- Education
- Job Satisfaction
- Work-Life Balance
- Years at Company
- Performance Rating
- Business Travel
- Overtime
- and other HR-related attributes.

---

## Project Workflow

### 1. Database Design

- Created an HR Analytics database in SQL Server.
- Designed the employee table with appropriate data types and constraints.
- Imported HR employee data into SQL Server.

---

### 2. Data Cleaning

Performed data quality checks by:

- Removing duplicate employee records using CTEs and `ROW_NUMBER()`
- Validating imported data
- Verifying missing values
- Checking department consistency
- Validating attrition values

---

### 3. SQL Data Preparation

Created reusable SQL Views for Power BI including:

- Employee Master View
- KPI Summary
- Attrition by Gender
- Attrition by Education
- Attrition by Age Group
- Attrition by Salary
- Attrition by Years at Company
- Attrition by Job Role
- Job Role vs Job Satisfaction

These views act as the reporting layer for the dashboard.

---

## Dashboard Features

The Power BI dashboard provides interactive analysis of:

### Workforce Overview

- Total Employees
- Attrition Count
- Attrition Rate
- Average Age
- Average Salary
- Average Years at Company

### Attrition Analysis

- Department-wise Attrition
- Job Role Analysis
- Salary Slab Analysis
- Education Field Analysis
- Age Group Analysis
- Years at Company Analysis
- Gender-wise Attrition

### Interactive Filtering

Users can filter dashboard insights by department and other available dimensions to explore workforce trends.

---

## Key Business Insights

The analysis revealed several workforce trends:

- Sales department recorded the highest employee attrition.
- Employees earning less than ₹5K per month experienced the highest turnover.
- Employees aged 26–35 represented the largest attrition group.
- Most resignations occurred during the first year of employment.
- Laboratory Technicians showed the highest attrition among all job roles.

These insights can support HR teams in improving employee retention strategies, compensation planning, and workforce management.

---

## SQL Concepts Used

- CREATE DATABASE
- CREATE TABLE
- Data Import
- Common Table Expressions (CTEs)
- ROW_NUMBER()
- CASE Statements
- Aggregate Functions
- GROUPING SETS
- Views
- Data Validation Queries
- ISNULL()

---

## Power BI Concepts

- Data Modeling
- SQL Views as Data Source
- KPI Cards
- Bar Charts
- Column Charts
- Donut Charts
- Matrix Visuals
- Interactive Filters
- DAX Measures

---

## DAX Measures

Examples include:

- Total Employees
- Attrition Count
- Attrition Rate
- Average Age
- Average Salary
- Average Years at Company

---

## Tech Stack

- SQL Server
- SQL Server Management Studio (SSMS)
- SQL
- Power BI
- DAX
- Git
- GitHub

---

## Repository Structure

```
HR-Analytics-Dashboard/
│
├── create table.sql
├── remove_duplicates.sql
├── validation.sql
├── views.sql
├── Dashboard.pbix
├── README.md
└── Dataset/
```

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Designing relational databases
- Cleaning and validating real-world datasets
- Writing reusable SQL queries and views
- Preparing datasets for BI reporting
- Building interactive Power BI dashboards
- Extracting business insights from HR data
- Applying SQL and Power BI together in an end-to-end analytics workflow

---

## Author

**Suhani Nautiyal**

GitHub: https://github.com/SuhaniNautiyal
