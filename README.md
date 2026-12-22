
# Task 01 — Retail Transaction Data Cleaning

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




# Task 02 — Sales and Margin Analysis

## Project Objective

The objective of Task 02 is to analyze cleaned retail transaction data and understand sales performance, gross profit, gross margin and product returns.

This project uses Python and Pandas for data analysis and Excel for presenting the results.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- OpenPyXL
- Microsoft Excel
- VS Code

## Input Dataset

The analysis uses the cleaned dataset generated during Task 01:

`data/processed/retail-sales-cleaned.csv`

The dataset contains 483 cleaned transaction records and 10 columns.

## Analysis Performed

1. Loaded and inspected the cleaned dataset.
2. Checked missing values and transaction return status.
3. Converted dates into monthly periods.
4. Calculated net sales and total cost.
5. Calculated gross profit and gross margin.
6. Analyzed monthly performance.
7. Analyzed category performance.
8. Analyzed regional performance.
9. Calculated return rates.
10. Exported results into a multi-sheet Excel workbook.

## KPI Definitions

| KPI | Formula |
|---|---|
| Net Sales | Quantity × Unit Price |
| Cost | Quantity × Unit Cost |
| Gross Profit | Net Sales − Cost |
| Gross Margin (%) | Gross Profit / Net Sales × 100 |
| Return Rate (%) | Returned Transactions / Total Valid Transactions × 100 |

Returned transactions are excluded from net sales and cost calculations.

## Key Results

| KPI | Result |
|---|---:|
| Total Transactions | 483 |
| Returned Transactions | 39 |
| Return Rate | 8.07% |
| Net Sales | 699,180.00 |
| Total Cost | 454,517.12 |
| Gross Profit | 244,662.88 |
| Gross Margin | 34.99% |

## Business Findings

- March recorded the highest monthly net sales.
- May generated the highest monthly gross profit.
- Home was the highest-performing category by net sales and gross profit.
- West generated the highest regional net sales.
- North achieved the highest regional gross margin.

## Validation

Three test cases were performed:

- T01: Normal input — Passed.
- T02: Empty input — Passed.
- T03: Negative quantity constraint — Passed.

Detailed evidence is available in:

`reports/task02-validation-results.csv`

## Output Files

The final analysis workbook is available at:

`output/sales_margin_analysis.xlsx`

The workbook contains five worksheets:

1. KPI_Summary
2. Monthly_Analysis
3. Category_Analysis
4. Region_Analysis
5. Detailed_Analysis

The numerical findings are documented in:

`reports/task02-findings.md`

## Assumptions and Limitations

- The dataset represents fictional retail transactions.
- Returned transactions are excluded from net sales and cost.
- Quantity must be greater than zero.
- Unit price and unit cost cannot be negative.
- Gross margin is reported as N/A when net sales are zero.
- The analysis covers January to May 2026.
- Gross profit does not account for operating expenses, taxes or other business expenses.

## How to Run Task 02

1. Clone or download the project.
2. Create and activate a Python virtual environment.
3. Install the dependencies listed in `requirements.txt`.
4. Open `notebooks/sales_margin_analysis.ipynb`.
5. Run the notebook cells in order.
6. Check the generated Excel workbook in the `output` folder.

