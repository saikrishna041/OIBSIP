# Data Cleaning: Customer Dataset

**Oasis Infobyte SIP | Data Analytics | Level 1 | Task 3: Cleaning Data**

## Objective
Demonstrate data cleaning skills by transforming a messy customer dataset into a clean, structured, analysis-ready dataset, and documenting every cleaning decision.

## Tech Stack
- Python
- Pandas
- NumPy
- Jupyter Notebook / Google Colab

## Dataset
`messy_customer_data.csv` has 525 rows and 8 columns: CustomerID, Name, Gender, Age, City, Join_Date, Purchase_Amount, Rating. The data is synthetic (generated for practice) and contains these problems:
- Missing values in several columns
- 25 duplicate rows
- Inconsistent text (Male / male / M / MALE, mixed-case city names with extra spaces)
- Join_Date in 3 different formats
- Purchase_Amount stored as text (for example `Rs.2500`)
- Outliers (impossible ages such as 150 and 999, extreme purchase amounts)

## Key Activities
1. Load the dataset and generate a data quality report
2. Remove duplicate records
3. Standardise inconsistent text (Gender, City)
4. Correct data types (dates, amounts, IDs)
5. Detect and handle outliers (impossible ages, IQR method for amounts)
6. Handle missing values (median for numeric, mode for categorical)
7. Compare before and after cleaning results
8. Export the cleaned dataset to a CSV file

## Cleaning Decisions
| Problem | Action | Reason |
|---|---|---|
| Duplicate rows | Removed | The same customer would be counted twice |
| Gender, City text | Trimmed and mapped to one standard form | Same value was written in many ways |
| Join_Date | Converted to datetime | Needed for any date analysis |
| Purchase_Amount | Removed "Rs." and converted to float | Numbers cannot be stored as text |
| Impossible ages (below 0 or above 100) | Set to missing, then filled | They are data entry errors |
| Extreme purchase amounts | Capped using the IQR method | Keeps the row and its other information |
| Missing numeric values | Filled with the median | Median is not affected by outliers |
| Missing categorical values | Filled with the mode | Most common value is the safest fill |

## Before vs After
| Metric | Before | After |
|---|---|---|
| Rows | 525 | 500 |
| Null values | 171 | 0 |
| Duplicate rows | 25 | 0 |
| Columns with wrong data type | 3 | 0 |

## Files
- `Task3_Data_Cleaning.ipynb`: complete cleaning notebook
- `messy_customer_data.csv`: raw dataset
- `cleaned_customer_data.csv`: cleaned dataset

## Outcome
The raw data is now a clean dataset with no missing values, no duplicates and correct data types, ready for further analysis.
