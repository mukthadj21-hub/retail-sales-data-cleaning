Retail Transaction Data Cleaning and Validation Report

Project Overview and Workflow:
This project cleans raw retail transaction data from retail-sales-raw.csv, isolates corrupt records into quality_log.csv, and exports clean data to retail-sales-clean.csv for analysis.

1. Ingestion: Loaded 525 raw transactions and removed 25 exact duplicates.
2. Standardization: Cleaned extra spaces from the category column.
3. Date Handling: Converted transaction dates strictly to YYYY-MM-DD. A total of 10 unparseable dates were caught and quarantined without breaking the pipeline.
4. Price Checking: Flagged 8 records with missing, zero, or negative unit prices.
5. Quarantine: A total of 17 records failed validation (with 1 record failing both date and price rules). These were moved to quality_log.csv with clear reasons.
6. Calculated Column: Added total_amount by multiplying quantity by unit_price on the clean records.
7. Output: Exported retail-sales-clean.csv with 483 clean rows and quality_log.csv with 17 flagged rows.

Validation Results:
The pipeline passed all 3 test cases in the validation template:
- T01 Normal input: PASS. Clean records were retained and total_amount was calculated correctly.
- T02 Missing or empty input: PASS. Records with missing or non-positive prices were excluded and logged.
- T03 Constraint violation: PASS. Corrupted date formats were safely caught and moved to quarantine.

Setup and Assumptions:
- Tools used: Python 3 and Pandas in Jupyter Notebook.
- Reproducibility: Run all notebook cells from top to bottom.
- Business rule: Corrupted dates and bad prices were quarantined instead of guessed to protect financial reporting integrity.



# Retail Profitability & Sales Margin Analysis (Task 2)

## 1. Project Overview
This analysis computes Net Sales, Cost, Gross Profit, Gross Margin %, and Regional Return Rates using validated retail sales transactions (`retail-sales-clean.csv`). The objective is to identify product category profitability and regional return variations while enforcing business KPI constraints.

## 2. Business Logic & Implementation Rules
* **Exclusion of Returns:** Orders marked as returned (`returned == 1`) are strictly excluded from Net Sales, Total Cost, and Gross Profit calculations, as refunded transactions generate no realized business revenue.
* **Financial Metric Formulas:**
  * $\text{Net Sales} = \text{quantity} \times \text{unit\_price}$
  * $\text{Total Cost} = \text{quantity} \times \text{unit\_cost}$
  * $\text{Gross Profit} = \text{Net Sales} - \text{Total Cost}$
  * $\text{Gross Margin \%} = (\text{Gross Profit} / \text{Net Sales}) \times 100$
* **Zero Denominator Handling:** Guarded against division-by-zero errors when Net Sales equals zero by assigning `N/A`.
* **Standardization:** Resolved categorical casing inconsistencies across `category` and `region` (e.g., standardizing `Home` and `home`) to ensure accurate aggregation.

## 3. Key Numerical Findings
1. **Top Revenue & Profit Driver:** The **Home** category delivered the highest net sales ($190,450.00) and the highest profitability margin (**36.02%**, generating $68,606.18 in gross profit).
2. **Stable Cross-Category Margins:** The store achieved an overall gross margin of **34.99%** on total net sales of **$699,180.00**. Margin performance across all four categories remained tightly clustered between **33.91%** (Office) and **36.02%** (Home).
3. **Geographic Return Disparities:** The overall return rate across all 483 clean transactions was **8.07%** (39 returned orders). However, regional rates varied considerably, with the **South** recording the highest return frequency (**9.73%**) and the **West** achieving the lowest (**6.54%**).

## 4. Quality & Validation Summary
All three predefined validation test cases (`validation-template-task2.csv`) achieved a **100% PASS** rate:
* **T01 (Normal Input):** Verified standard arithmetic for Net Sales, Profit, and Margin.
* **T02 (Missing/Empty Input):** Handled zero net sales edge cases safely with `N/A` without script crashes.
* **T03 (Constraint Violation):** Confirmed returned orders (`returned == 1`) contribute $0.0 to Net Sales and Profit.

## 5. Assumptions and Limitations
* **Synthetic Cost Structure:** Assumes supplier unit costs remained constant per order and does not account for bulk shipping discounts, restocking fees, or regional tax differences.
* **Return Processing Timing:** Assumes returns occurred within the same accounting cycle and treats returned inventory as zero-revenue with zero lost product cost.
*
