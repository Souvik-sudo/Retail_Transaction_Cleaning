# Task 02 — Sales and Margin Analysis

## 1. Project Overview

This project analyzes a fictional retail transaction dataset to understand sales performance, costs, gross profit, margins and product returns.

**Tools used:**
- Python
- Pandas
- NumPy
- Jupyter Notebook
- OpenPyXL
- Microsoft Excel

## 2. Dataset Overview

- Total transactions analyzed: 483
- Non-returned transactions: 444
- Returned transactions: 39
- Analysis period: January–May 2026
- Regions: East, West, North and South
- Product categories: Accessories, Electronics, Home and Office

## 3. KPI Summary

| KPI | Result |
|---|---:|
| Total Transactions | 483 |
| Returned Transactions | 39 |
| Return Rate | 8.07% |
| Net Sales | 699,180.00 |
| Total Cost | 454,517.12 |
| Gross Profit | 244,662.88 |
| Gross Margin | 34.99% |

## 4. Business Findings

### Finding 1 — Monthly Performance

March generated the highest net sales of 150,400.00. However, May generated the highest gross profit of 51,560.21. February achieved the highest gross margin of 37.13%.

### Finding 2 — Category Performance

The Home category generated the highest net sales of 190,450.00 and gross profit of 68,606.18. Electronics had the highest return rate at approximately 10.08%.

### Finding 3 — Regional Performance

The West region generated the highest net sales of 195,320.00 and gross profit of 67,471.98. North achieved the highest gross margin at approximately 36.17%.

## 5. Calculation Methodology

- Net Sales = Quantity × Unit Price
- Cost = Quantity × Unit Cost
- Gross Profit = Net Sales − Cost
- Gross Margin (%) = Gross Profit / Net Sales × 100
- Return Rate (%) = Returned Transactions / Total Valid Transactions × 100

Returned transactions were excluded from net sales and cost calculations.

## 6. Validation Results

Three validation cases were performed:

1. Normal input — Passed.
2. Empty input — Passed.
3. Negative quantity constraint — Passed.

All three tests produced the expected results.

See `task02-validation-results.csv` for expected results, observed results and evidence.

## 7. Assumptions

- The dataset represents fictional retail transactions.
- Returned transactions are excluded from net sales and cost.
- Return rate is calculated using all valid transactions as the denominator.
- Quantity must be greater than zero.
- Unit price and unit cost cannot be negative.
- Gross margin is reported as N/A when net sales are zero.

## 8. Limitations

- The analysis covers only January–May 2026.
- The dataset is synthetic and does not represent actual company performance.
- The analysis measures gross profit, not net profit.
- Operating expenses, taxes and other business costs are not included.

## 9. Deliverables

- `output/sales_margin_analysis.xlsx`
- `reports/task02-validation-results.csv`
- `reports/task02-findings.md`
- `notebooks/sales_margin_analysis.ipynb`