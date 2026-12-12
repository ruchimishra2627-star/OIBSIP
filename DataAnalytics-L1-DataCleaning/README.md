# Data Cleaning Project

## Project Overview
This project focuses on cleaning and preprocessing a messy customer sales dataset using Python and Pandas.

## Dataset Information
- **Original Records:** 10,200
- **Columns:** 12
- **Original Missing Values:** 7,804
- **Original Exact Duplicate Records:** 15

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Performed
- Standardized column names and categorical values.
- Removed 15 exact duplicate records.
- Handled missing values using median and mode imputation where appropriate.
- Corrected Age, Date, Phone Number and other data types.
- Identified and handled invalid values and outliers in Purchase Amount.
- Performed final data quality checks.

## Final Results
- **Final Records:** 10,185
- **Columns:** 12
- **Remaining Missing Values:** 2,034

Some missing Customer IDs and Last Purchase Dates were retained because they could not be reliably inferred.

## Project Files
- `OIBSIP_Task3_Data_Cleaning.ipynb` – Complete data cleaning workflow.
- `messy_customer_sales_data.csv` – Original dataset.
- `Cleaned_Customer_Sales_Data.csv` – Cleaned dataset.
  
## Duplicate Records – Final Note

- Initially, 15 exact duplicate rows were identified and removed.
- After data standardisation and missing-value imputation, 182 duplicate matches appeared.
- These records were investigated and retained because they were not exact duplicates in the original dataset.
- No additional rows were removed based only on the final duplicate count.

## Conclusion
The project demonstrates practical data cleaning and preprocessing techniques to improve dataset consistency and quality.

