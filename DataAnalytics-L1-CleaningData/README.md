# OIBSIP – Data Analytics Internship

## Level 1 – Task 3: Cleaning Data

**Prepared by:** Prajnya Paramita Bhol  
**Organisation:** Oasis Infobyte  
**Internship Programme:** AICTE OIB-SIP  
**Track:** Data Analytics

---

## 1. Project Overview

This project focuses on cleaning and transforming a deliberately messy customer orders dataset into a consistent and analysis-ready dataset.

The objective is to identify data quality issues, apply appropriate cleaning techniques, document each decision, and produce reliable outputs using Python.

## 2. Project Objectives

- Identify missing values and duplicate records.
- Detect inconsistent and incorrectly formatted data.
- Standardise customer information and categorical values.
- Convert dates and monetary values into appropriate data types.
- Detect and evaluate outliers using the IQR method.
- Generate before-and-after data quality reports.
- Export the final cleaned dataset into CSV format.

## 3. Dataset Description

**Dataset:** Dirty Customer Orders

**Original dataset dimensions:** 155 rows × 8 columns

The dataset contains the following fields:

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Name | Customer name |
| Email | Customer email address |
| Phone | Customer phone number |
| Country | Customer country |
| SignupDate | Customer registration date |
| Category | Product category |
| OrderAmount | Monetary order amount |

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

## 5. Data Quality Issues Identified

The original dataset contained:

- Missing values across multiple columns.
- Completely empty records.
- Duplicate records.
- A repeated header row within the data.
- Inconsistent country names and product categories.
- Mixed date formats.
- Monetary values containing currency symbols, commas and USD text.
- Negative monetary amounts represented using parentheses.

## 6. Data Cleaning Methodology

### 6.1 Missing Value Analysis

Missing values were examined column by column.

Missing Email, Phone and OrderAmount values were preserved rather than replaced with invented information.

### 6.2 Duplicate and Empty Record Removal

- Removed 5 completely empty rows.
- Removed 7 duplicate record copies.
- Removed 1 repeated header row.

### 6.3 Data Standardisation

Standardised customer names and email addresses by correcting spacing and letter case.

Country names were consolidated into consistent labels:

- United States
- United Kingdom
- Saudi Arabia
- Germany
- Australia
- Canada

Product categories were standardised into:

- Sports
- Clothing
- Electronics
- Books
- Toys
- Home & Garden

### 6.4 Data Type Correction

- CustomerID converted to string.
- Phone converted to string.
- SignupDate converted to datetime.
- OrderAmount converted to numeric format.

### 6.5 Monetary Value Cleaning

Removed currency symbols, commas and USD text from monetary values.

Amounts represented in parentheses were converted into negative numeric values.

### 6.6 Outlier Detection and Treatment

The Interquartile Range (IQR) method was used to identify outliers in the OrderAmount column.

**Outlier analysis results:**

| Metric | Value |
|---|---:|
| Valid numeric amounts | 112 |
| Q1 | 144.91 |
| Q3 | 1,671.59 |
| IQR | 1,526.68 |
| Lower boundary | -2,145.10 |
| Upper boundary | 3,961.60 |
| Outliers detected | 5 |

All five detected outliers were retained.

The original dataset represented these values as negative amounts. They may represent refunds, returns or financial adjustments, but their exact meaning could not be confirmed from the available data.

Therefore, the values were retained without capping or removal.

## 7. Before-and-After Data Quality Comparison

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 155 | 142 |
| Total Columns | 8 | 8 |
| Missing Cells | 91 | 46 |
| Duplicate Rows | 11 | 0 |

**Records removed:** 13

## 8. Final Dataset Quality

- Final records: 142
- Final columns: 8
- Duplicate rows: 0
- Missing Email values: 13
- Missing Phone values: 3
- Missing OrderAmount values: 30
- Outliers detected and retained: 5

## 9. Project Files

| File | Description |
|---|---|
| `Data_Cleaning_Project.ipynb` | Complete Python cleaning notebook |
| `dirty_customer_orders.xlsx` | Original dataset |
| `cleaned_customer_orders.csv` | Final cleaned dataset |
| `data_quality_report.csv` | Final data quality report |
| `before_after_summary.csv` | Before-and-after comparison |
| `README.md` | Project documentation |
| `Screenshots/` | Project evidence and outputs |
| `Demo/` | Project demonstration video |

## 10. Conclusion

The project successfully transformed a deliberately messy customer orders dataset into a more consistent and analysis-ready dataset.

Through systematic data inspection, missing-value analysis, duplicate removal, standardisation, data type correction, monetary value cleaning and outlier evaluation, the dataset's overall quality was improved.

The final cleaned dataset and supporting reports were exported and successfully verified.

---
