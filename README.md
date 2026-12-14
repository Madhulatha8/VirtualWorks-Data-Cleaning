# VirtualWorks Data Cleaning Project

## Project Overview
This project focuses on cleaning and preparing a raw retail orders dataset using Python and Pandas. The objective is to improve data quality, consistency, and reliability for further analysis.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook
- VS Code

## Dataset Information
- Original records: 1,251
- Cleaned records: 1,214
- Columns: 13
- Exact duplicate rows removed: 37

## Data Cleaning Tasks
1. Loaded the raw retail orders dataset.
2. Created a copy to preserve the original data.
3. Removed exact duplicate rows.
4. Converted order dates into datetime format.
5. Standardized text values and removed extra spaces.
6. Standardized city, category, and payment method names.
7. Converted numeric columns into appropriate data types.
8. Standardized discount values into decimal format.
9. Removed currency symbols and commas from unit prices.
10. Filled missing state values using city-to-state mapping.
11. Replaced missing payment methods with "Unknown".
12. Validated ratings against the expected 1–5 range.
13. Checked repeated order IDs and unusual quantities.

## Final Data Quality Checks
- Total cleaned records: 1,214
- Exact duplicate rows: 0
- Repeated order IDs: 3 additional occurrences, retained for review.
- Zero or negative quantities: 18, retained pending business-rule confirmation.

Some missing values remain because they could not be reliably inferred:
- City: 11
- Unit price: 27
- Discount: 46
- Rating: 359

These values were retained as missing rather than replaced with unsupported assumptions.

## Project Files
- `retail_orders_raw.csv` – Original dataset.
- `retail_orders_cleaned.csv` – Cleaned dataset.
- `cleaning_log.csv` – Record of cleaning operations.
- `VirtualWorks_Data_Cleaning.ipynb` – Jupyter Notebook containing the cleaning process.
 
## Conclusion
The project demonstrates practical data cleaning skills using Python, Pandas, and NumPy. The dataset was standardized, validated, and prepared for further analysis while preserving the original raw data.