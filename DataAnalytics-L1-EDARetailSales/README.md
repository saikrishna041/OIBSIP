# EDA on Retail Sales Data

**Oasis Infobyte SIP | Data Analytics | Level 1 | Task 1**

## Objective
Explore a retail sales dataset to find sales trends, customer behaviour and product performance, and give actionable business recommendations.

## Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Dataset
`retail_sales_data.csv` has 1,500 transactions from January 2024 to December 2025, with 10 columns: Transaction_ID, Date, Customer_ID, Gender, Age, Product_Category, Product_Name, Quantity, Price_per_Unit, Total_Amount. The data is synthetic (generated for practice).

## Analysis Performed
1. Data inspection (shape, data types, nulls, duplicates)
2. Descriptive statistics (mean, median, mode, standard deviation)
3. Monthly and quarterly sales trends
4. Customer demographics (age groups, gender)
5. Top 10 products and revenue by category
6. Correlation heatmap
7. Extra insights: category share by age group, weekday vs weekend sales

## Key Findings
- Q4 (October to December) is the strongest quarter in both years.
- Electronics earns about 52% of total revenue, and smartphones are the top product.
- Price per unit drives transaction value (correlation 0.88); age has almost no effect on spending.
- Customers under 25 buy mostly Electronics and Clothing; older customers buy more Home & Kitchen products.
- Weekends have more transactions per day than weekdays.

## Business Recommendations
1. Stock up and run promotions before Q4.
2. Protect and grow Electronics, and bundle accessories with phones.
3. Target marketing by age group.
4. Add staff and weekend offers.
5. Raise the value of Groceries with larger packs and combos.

## Files
- `Task1_Retail_Sales_EDA.ipynb`: analysis notebook
- `retail_sales_data.csv`: dataset
- `screenshots/`: chart screenshots
