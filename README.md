\# Task 1: Data Cleaning and Preprocessing



\## Objective



The objective of this task was to clean and preprocess the Customer Personality Analysis dataset using Python and Pandas.



\## Dataset



\* Dataset: Customer Personality Analysis

\* Original Rows: 2240

\* Original Columns: 29



\## Tools Used



\* Python

\* Pandas

\* Google Colab



\## Data Cleaning Steps



\### 1. Missing Values



\* Identified 24 missing values in the `Income` column.

\* Filled the missing values using the median income because the dataset contained an extreme income value.

\* Final missing values: 0.



\### 2. Duplicate Records



\* Checked for duplicate rows.

\* No duplicate rows were found.



\### 3. Text Standardization



\* Removed unnecessary leading and trailing spaces from text columns.

\* Inspected `Education` and `Marital\_Status` values for consistency.



\### 4. Date Formatting



\* Converted `Dt\_Customer` from object/text format to datetime.

\* Original dates followed the DD-MM-YYYY format.



\### 5. Column Name Standardization



\* Converted column names to lowercase.

\* Standardized column naming for easier processing.



\### 6. Data Type Checking



\* Checked the data types of all columns.

\* Converted the customer date column to a proper datetime data type.



\### 7. Outlier Inspection



\* Identified an extreme `Income` value of `666666`.

\* The value was retained because there was insufficient evidence to determine the correct replacement.



\### 8. Data Quality Check



\* Identified an unusually low `Year\_Birth` value of `1893`.

\* The value was retained because there was insufficient evidence to determine whether it was incorrect.



\## Final Result



\* Final Rows: 2240

\* Final Columns: 29

\* Missing Values: 0

\* Duplicate Rows: 0



\## Files



\* `marketing\_campaign.csv` - Original dataset

\* `cleaned\_dataset.csv` - Cleaned dataset

\* `Task\_1\_Data\_Cleaning.ipynb` - Python notebook containing the data cleaning process

\* `README.md` - Project documentation



\## Conclusion



The dataset was successfully cleaned and prepared for further analysis. Missing values were handled, duplicate records were checked, text and column names were standardized, date formatting was corrected, and potential outliers were inspected.



