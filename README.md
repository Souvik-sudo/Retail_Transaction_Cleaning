
# Retail Transaction Data Cleaning

## 1. Project Overview

This project focuses on cleaning and validating a simulated retail transaction dataset using Python and Pandas.

The objective is to identify duplicate records, invalid dates, missing prices and inconsistent category labels.

## 2. Dataset Information

- Source: Supplied internship practice dataset
- Original Records: 525
- Columns: 8
- Data Type: CSV

## 3. Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook

## 4. Data Cleaning Operations

1. Inspected the dataset structure.
2. Identified and removed exact duplicate records.
3. Standardized category labels.
4. Identified invalid transaction dates.
5. Quarantined records with invalid dates.
6. Quarantined records with missing unit prices.
7. Calculated transaction values for valid, non-returned transactions.

## 5. Final Data Summary

- Original records: 525
- Duplicate records removed: 25
- Quarantined records: 17
- Accepted records: 483

## 6. Validation

Three validation cases were performed:

- T01: Normal input
- T02: Missing or empty input
- T03: Constraint violation

## 7. Project Deliverables

- Cleaned CSV
- Quarantined records CSV
- Duplicate records CSV
- Quality log
- Validation results
- Data cleaning notebook

## 8. How to Run

Install the dependencies:

pip install -r requirements.txt

Open the notebook:

notebooks/data_cleaning.ipynb

Execute all cells from top to bottom.

## 9. Limitations

- The dataset is fictional practice data.
- Missing prices are quarantined rather than estimated.
- Invalid dates are quarantined rather than corrected.
- No real customer or company data is used.
