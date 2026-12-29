# OIBSIP
Oasis Infobyte Internship Projects

# EDA on Retail Sales Data

**Oasis Infobyte SIP | Data Analytics | Level 1 | Task 1**

## Objective
Perform exploratory data analysis on a real retail sales dataset to uncover sales patterns, customer behaviour and product performance, and give actionable business recommendations.

## Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Dataset
Superstore Sales Dataset (Kaggle), file `train.csv`: 9,800 order lines from a US retailer, January 2015 to December 2018, with 18 columns including Order Date, Customer ID, Segment, Region, State, Category, Sub-Category, Product Name and Sales.

**Note:** the dataset has no age or gender columns, so the customer analysis uses Customer Segment, Region, State and customer buying behaviour instead.

## Analysis Performed
1. Data inspection (shape, data types, null values, duplicates)
2. Data preparation (filled 11 missing postal codes, removed 1 duplicate row, converted dates, created Year, Month, Quarter and Shipping_Days columns)
3. Descriptive statistics (mean, median, mode, standard deviation)
4. Monthly, quarterly and yearly sales trends (line charts)
5. Customer analysis by segment, region and state, and customer buying behaviour
6. Top 10 products, sales by category and sub-category
7. Customer-level correlation heatmap
8. Extra insights: seasonality by calendar month, and customer concentration (Pareto analysis)
9. Shipping mode analysis

## Key Findings
- Total sales are about $2.26 million. Sales dipped about 4% in 2016, then grew about 31% in 2017 and 20% in 2018.
- Q4 (October to December) is the strongest quarter in every year.
- September, November and December bring about 43% of all sales.
- The top 20% of customers bring about 48% of total sales.
- California and New York together make about 33% of sales. The South is the weakest region.
- Technology is the top category (about 37% of sales). The Canon imageCLASS 2200 Advanced Copier is the best-selling product by a large margin.
- Office Supplies has the most order lines but the lowest revenue, because its items are cheap.
- Standard Class is used for about 60% of order lines.

## Screenshots

### Monthly Sales
![Monthly Sales](screenshots/monthly_sales.png)

### Quarterly Sales
![Quarterly Sales](screenshots/quarterly_sales.png)

### Top 10 Best-Selling Products
![Top 10 Products](screenshots/top10_products.png)

### Correlation Heatmap
![Correlation Heatmap](screenshots/heatmap.png)

### Seasonality by Calendar Month
![Seasonality](screenshots/seasonality.png)

## Business Recommendations
1. **Prepare for September and Q4.** These months bring about 43% of yearly sales, so inventory, staffing and marketing should be ready before September.
2. **Focus on Technology and big-ticket equipment.** Phones, copiers and machines earn high revenue per sale, so keep them in stock and promote them.
3. **Protect the top customers.** The top 20% of customers produce about 48% of sales, so a loyalty or key-account programme is worth the effort.
4. **Grow the South region and smaller states.** California and New York provide about a third of sales, while the South is the weakest region.
5. **Increase basket size in Office Supplies.** Bundles, multi-packs and minimum-order discounts can lift the value of each order.

## Files
- `Task1_Retail_Sales_EDA.ipynb`: analysis notebook with code, charts and written observations
- `train.csv`: dataset
- `screenshots/`: chart images used in this README

## How to Run
1. Open the notebook in Google Colab.
2. Upload `train.csv` using the folder panel on the left.
3. Click **Runtime → Run all**.

