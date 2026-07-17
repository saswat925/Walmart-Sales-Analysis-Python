# End-to-End Walmart Sales Analysis using Python

## Project Overview

This project presents an end-to-end Exploratory Data Analysis (EDA) of Walmart sales data using Python. The objective of this project is to analyze sales performance, profitability, customer behavior, and business trends across multiple branches, cities, and product categories between 2019 and 2023.

The project demonstrates practical Data Analyst skills, including data cleaning, feature engineering, data visualization, business analysis, and insight generation.


## Project Objectives

- Perform end-to-end data cleaning.
- Generate business KPIs.
- Analyze sales and profit performance.
- Identify top-performing branches and cities.
- Evaluate category performance.
- Analyze customer behavior.
- Study payment method preferences.
- Perform monthly, day-wise, hour-wise, and year-wise analysis.
- Generate actionable business insights.

---

## Dataset Information

| Attribute | Value |
|----------|------|
| Total Records | 10,000 |
| Total Columns | 13 |
| Total Sales | $1.21 Million |
| Total Profit | $476K |
| Total Transactions | 10,000 |
| Total Branches | 100 |
| Total Cities | 98 |
| Total Categories | 6 |
| Years Covered | 2019–2023 |

---

## Dataset Columns

| Column Name |
|------------|
| invoice_id |
| Branch |
| City |
| category |
| unit_price |
| quantity |
| date |
| time |
| payment_method |
| rating |
| profit_margin |
| sales_amount |
| profit |

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

```text
Raw Dataset
     ↓
Data Cleaning
     ↓
Feature Engineering
     ↓
Exploratory Data Analysis (EDA)
     ↓
Data Visualization
     ↓
Business Insights
     ↓
Conclusion
```

---

## Data Cleaning

The following steps were performed during data cleaning:

- Checked missing values.
- Removed duplicate records.
- Validated data types.
- Converted Date column into datetime format.
- Standardized Time column.
- Verified numerical columns.
- Removed inconsistencies from the dataset.
- Created derived columns.

### Derived Columns

```python
sales_amount = unit_price * quantity

profit = sales_amount * profit_margin
```

---

## Key Performance Indicators (KPIs)

| KPI | Value |
|----|------:|
| Total Sales | $1.21M |
| Total Profit | $476K |
| Total Quantity Sold | 23,483 |
| Total Transactions | 10,000 |
| Total Cities | 98 |
| Total Branches | 100 |
| Total Categories | 6 |

---

## Exploratory Data Analysis

### 1. Branch Analysis

- Identified top-performing Walmart branches.
- Compared branch-wise sales performance.

#### Key Insight

> WALM009 generated the highest sales among all branches.

---

### 2. City Analysis

Top Revenue-Generating Cities:

1. Weslaco
2. Waxahachie
3. Plano
4. San Antonio
5. Port Arthur

#### Key Insights

- Weslaco generated the highest revenue.
- Significant differences in sales performance were observed across cities.

---

### 3. Category Analysis

| Category | Sales |
|--------|------:|
| Fashion Accessories | $489K |
| Home & Lifestyle | $489K |
| Electronic Accessories | $78K |
| Food & Beverages | $53K |
| Sports & Travel | $52K |
| Health & Beauty | $47K |

#### Key Insights

- Fashion Accessories and Home & Lifestyle dominated sales and profit.
- Health & Beauty was the lowest-performing category.

---

### 4. Payment Method Analysis

Payment methods analyzed:

- Cash
- Credit Card
- E-wallet

#### Key Insights

- Customers showed a preference for digital payment methods.
- E-wallet and Credit Card transactions contributed significantly to overall sales.

---

### 5. Customer Rating Analysis

#### Key Insights

- Customer ratings remained consistently high.
- Walmart maintained a strong customer satisfaction level.

---

### 6. Monthly Trend Analysis

The project analyzed sales and profit across months.

#### Key Insights

- Identified peak sales periods.
- Observed monthly fluctuations in business performance.

---

### 7. Day-wise Analysis

#### Key Insights

- Customer purchasing patterns varied throughout the week.
- Results can support workforce and operational planning.

---

### 8. Hour-wise Analysis

#### Key Insights

- Peak shopping hours were identified.
- Findings can be used to optimize staffing and inventory allocation.

---

### 9. Year-wise Analysis

| Year | Sales | Profit |
|-----|------:|------:|
| 2019 | $307.6K | $121.5K |
| 2020 | $219.4K | $85.7K |
| 2021 | $233.1K | $92.1K |
| 2022 | $217.4K | $85.1K |
| 2023 | $232.3K | $91.7K |

#### Key Insights

- 2019 was the highest-performing year.
- Sales declined during 2020.
- The business demonstrated resilience and recovery between 2021 and 2023.
- Profitability remained stable throughout the analysis period.

---

### 10. Correlation Analysis

A correlation matrix was created to identify relationships among key business metrics.

| Relationship | Correlation |
|-------------|------------:|
| Sales Amount vs Profit | 0.95 |
| Quantity vs Sales Amount | 0.80 |
| Quantity vs Profit | 0.76 |
| Unit Price vs Sales Amount | 0.53 |
| Rating vs Profit | 0.12 |

#### Key Insights

- Sales Amount is the strongest predictor of Profit.
- Quantity significantly influences both Sales and Profit.
- Customer Ratings have minimal impact on profitability.

---

## Visualizations Included

The project includes the following visualizations:

- KPI Charts
- Branch-wise Sales Analysis
- City-wise Sales Analysis
- Category Analysis
- Payment Method Analysis
- Monthly Trend Analysis
- Day-wise Trend Analysis
- Hour-wise Trend Analysis
- Year-wise Trend Analysis
- Correlation Heatmap

---

## Business Insights

1. Walmart generated more than **$1.21 Million** in sales.
2. Total profit exceeded **$476K**.
3. WALM009 emerged as the highest-performing branch.
4. Weslaco was the top-performing city.
5. Fashion Accessories and Home & Lifestyle contributed the highest revenue.
6. Health & Beauty was the lowest-performing category.
7. Customers showed a strong preference for digital payments.
8. Customer satisfaction remained consistently high.
9. Peak shopping hours provide opportunities for better workforce planning.
10. Sales and profit trends indicate stable business operations.
11. The business remained profitable throughout the 2019–2023 period.
12. Year-wise analysis highlights the organization's ability to recover from periods of lower performance.

---

## Conclusion

This project involved performing end-to-end Exploratory Data Analysis (EDA) on Walmart sales data using Python.

The analysis covered data cleaning, feature engineering, KPI generation, business analysis, and visualization across multiple dimensions, including branches, cities, categories, payment methods, and time-based trends.

Key findings indicate that Walmart maintained strong profitability, a broad geographical presence, and consistent customer satisfaction across the analysis period. The project also highlighted opportunities for improving staffing decisions, inventory management, and strategic planning through data-driven insights.

Overall, this project demonstrates practical Data Analyst capabilities, including:

- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Feature Engineering
- Business Analysis
- Trend Analysis
- Insight Generation
- Problem Solving
- Data-Driven Decision Making

This project serves as a portfolio-ready case study suitable for GitHub, LinkedIn, and Data Analyst job applications.

---

## Project Structure

```text
Walmart-Sales-Analysis/
│
├── Dataset/
│     └── walmart_sales_final.csv
│
├── Notebook/
│     └── Walmart_Sales_Analysis.ipynb
│
├
│
├── README.md


---

## Installation

```bash
git clone https://github.com/saswat925/walmart-sales-analysis-python.git

cd walmart-sales-analysis-python


## Requirements

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

---

## Skills Demonstrated

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Business Analysis
- KPI Analysis
- Data Visualization
- Trend Analysis
- Statistical Analysis
- Business Insights Generation

---

## Author

### Saswat Betta Aptakam

- Aspiring Data Analyst
- Python | SQL | Power BI
- GitHub: saswat925

---

## License

This project is licensed under the MIT License.
