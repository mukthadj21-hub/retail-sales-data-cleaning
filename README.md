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
