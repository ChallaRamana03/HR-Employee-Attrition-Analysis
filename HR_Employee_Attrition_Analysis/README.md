# HR Employee Attrition Analysis

## Project Overview

This project analyzes employee attrition patterns using Excel, SQL, and Power BI. The objective was to identify the key factors contributing to employee turnover and provide actionable insights that can help organizations improve employee retention.

---

## Business Problem

Employee attrition can increase recruitment costs, reduce productivity, and negatively impact business performance. Management wanted to understand why employees leave the organization and identify employee groups that are at a higher risk of attrition.

---

## Dataset Information

* Dataset: IBM HR Analytics Employee Attrition Dataset
* Total Records: 1,470 Employees
* Total Columns: 35 Attributes

The dataset contains employee demographic information, job-related details, compensation data, work experience, and attrition status.

---

## Tools Used

* Excel
* MySQL
* Power BI

---

## Excel Analysis

### Data Cleaning

Performed data quality checks to ensure the dataset was suitable for analysis:

* Checked for missing values
* Checked for duplicate records
* Reviewed data types
* Validated categorical values
* Identified constant columns such as EmployeeCount, Over18, and StandardHours

### Exploratory Data Analysis (EDA)

Created Pivot Tables to analyze:

* Overall Employee Attrition
* Department-wise Attrition
* Job Role-wise Attrition
* Overtime Analysis

### Key Findings from Excel

* Overall attrition rate was calculated at 16.12%
* Sales and Research & Development departments showed the highest employee turnover
* Laboratory Technicians and Sales Executives experienced the highest attrition among job roles
* Employees working overtime exhibited significantly higher attrition than non-overtime employees

---

## SQL Analysis

Imported the dataset into MySQL and performed business-focused analysis using SQL queries.

### SQL Analysis Performed

* Overall Attrition Rate Analysis
* Department-wise Attrition Analysis
* Job Role-wise Attrition Analysis
* Overtime Analysis
* Attrition Rate by Department
* Top Job Roles with Highest Attrition

### SQL Concepts Used

* SELECT
* WHERE
* GROUP BY
* ORDER BY
* Aggregate Functions
* CASE WHEN
* COUNT()
* SUM()
* ROUND()

---

## Power BI Dashboard

Developed an interactive Power BI dashboard to monitor employee attrition trends.

### KPI Cards

* Total Employees
* Employees Left
* Attrition Rate
* Average Monthly Income

### Visualizations

* Department-wise Attrition
* Job Role-wise Attrition
* Overtime Analysis
* Interactive Filters for Department, Gender, and Job Role

---

## Key Insights

* Analyzed 1,470 employee records to identify key drivers of employee attrition and workforce turnover.
* Identified an overall attrition rate of 16.12%, indicating that approximately 1 in 6 employees left the organization.
* Determined that Sales and Research & Development departments contributed the highest share of employee turnover.
* Found that Laboratory Technicians and Sales Executives experienced the highest attrition among all job roles.
* Revealed that employees working overtime exhibited significantly higher attrition compared to non-overtime employees, highlighting workload as a potential retention risk.
* Developed an interactive Power BI dashboard to monitor attrition trends across departments, job roles, and employee segments.

---

## Recommendations

* Review overtime policies and workload distribution.
* Improve retention strategies in high-turnover departments.
* Conduct employee engagement and satisfaction initiatives.
* Monitor attrition trends regularly using interactive dashboards.

---

## Conclusion

This project demonstrates an end-to-end Data Analyst workflow, including data cleaning, exploratory data analysis, SQL-based business analysis, dashboard development, and business insight generation using Excel, MySQL, and Power BI.
