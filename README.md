# E-Commerce Sales & Profitability Analysis

An end-to-end data analysis project using **Python, SQL and Power BI** to analyze 3,500 historical e-commerce sales records. The project looks at sales trends, product performance, regional demand and profitability, with a focus on one question: **which products and regions generate high sales but low profit?**

---

## Business Problem

An e-commerce company sells products in three categories (**Technology, Furniture, Office Supplies**) across four regions. Management has historical sales data but needs a clearer view of:

- Sales performance over time
- Regional demand
- Product and category performance
- Revenue and profitability
- Products that sell well but earn little profit

The goal is to turn this data into insights that support pricing, product and regional strategy.

## Objectives

- **Sales analysis:** total sales, total profit, number of transactions, monthly trends, best and worst months
- **Product analysis:** top products by sales, profit and quantity; category performance; low performers
- **Regional analysis:** compare sales and profit across the four regions and category performance within each
- **Profitability analysis:** profit margins by category, region and product; high-sales, low-profit products
- **Recommendations:** data-driven suggestions for pricing, cost review and regional strategy

## Dataset

- **Size:** 3,500 historical sales records (simulated e-commerce data)
- **Fields:** Order Date, Product Name, Category, Region, Quantity, Sales, Profit
- **Raw data:** `01_Raw_Dataset/`

## Tools & Technologies

| Area | Tools |
|------|-------|
| Data cleaning & EDA | Python (Pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook |
| Database & querying | SQL (MySQL) |
| Visualization & BI | Power BI, DAX |
| Version control | Git, GitHub |

## Project Workflow

```
Raw Data -> Data Profiling -> Data Cleaning -> Data Validation -> Feature Engineering
   -> Exploratory Data Analysis -> SQL Analysis -> Power BI Dashboard
   -> Insights -> Business Recommendations
```

1. **Data profiling & cleaning:** checked missing values, duplicates and data types; converted the order date; validated quantity, sales and profit
2. **Feature engineering:** created Year, Month, Month Name, Quarter and Profit Margin columns
3. **EDA:** analyzed sales, profit and quantity by month, product, category and region
4. **Profitability analysis:** compared margins and identified high-sales, low-profit products
5. **SQL analysis:** aggregation and grouping queries to answer the business questions
6. **Dashboard:** built a 5-page interactive Power BI report with KPIs and DAX measures

## Repository Structure

```
E-COMMERCE-SALES-PROFITABILITY-ANALYSIS/
│
├── 01_Raw_Dataset/            # Original dataset
├── 02_Clean_Dataset/          # Jupyter notebook: cleaning, feature engineering, EDA
├── 03_Sql_Analysis/           # SQL analysis output
├── 04_Powerbi_Report/         # Power BI dashboard (.pbix)
├── 4.1_Powerbi_Screenshot/    # Dashboard page screenshots
└── README.md
```

## Power BI Dashboard

The dashboard has five pages, each answering a specific business question.

### 1. Overview
How is the company performing overall?

![Overview](4.1_Powerbi_Screenshot/Page_01_Overview.png)

### 2. Sales & Trend Analysis
How are sales and profit changing over time?

![Sales and Trend Analysis](4.1_Powerbi_Screenshot/Page_02_Sales_%26_Trend_Analysis.png)

### 3. Product Performance
Which products and categories contribute the most?

![Product Performance](4.1_Powerbi_Screenshot/Page_03_Product_Performance.png)

### 4. Regional Analysis
Which regions perform best, and where is there room to improve?

![Regional Analysis](4.1_Powerbi_Screenshot/Page_04_Regional_Analysis.png)

### 5. Profitability Analysis
Which products and regions earn revenue but need profitability improvement?

![Profitability Analysis](4.1_Powerbi_Screenshot/Page_05_Profitability_Analysis.png)

## Key KPIs

| KPI | Value |
|-----|-------|
| Total Sales | [add value] |
| Total Profit | [add value] |
| Total Transactions | [add value] |
| Total Quantity Sold | [add value] |
| Overall Profit Margin | [add value]% |
| Average Transaction Value | [add value] |

> Overall profit margin = Total Profit / Total Sales x 100

## Key Insights

> Replace the placeholders below with your actual results from the notebook and dashboard.

- **Sales trend:** [Highest sales month] generated the highest sales, while [lowest month] was the lowest. [Describe any seasonal pattern or overall growth/decline.]
- **Categories:** [Category] generated the highest sales ([X]% of total), but [category] had the highest profit margin ([X]%).
- **Regions:** [Region] led in sales and profit, while [region] had the lowest profit margin ([X]%).
- **High sales, low profit:** [Product names] generated high revenue but had a profit margin below the median, so they need a pricing or cost review.
- **Sales vs profit:** [Describe whether higher sales or quantity led to higher profit.]

## Business Recommendations

- Focus on products with both strong sales and healthy margins
- Review pricing, discounts and costs for high-sales, low-profit products
- Study what works in the best-performing region and apply it to weaker regions
- Track profit margin alongside sales instead of relying on revenue alone

## Limitations

- The data is simulated, so results may not reflect a real company
- Only 3,500 records are included
- No customer-level data is available
- Detailed cost components (shipping, discounts) are not in the dataset
- Historical trends do not guarantee future performance

## Author

**P Siva Patra**
Aspiring Data Analyst | Python, SQL, Power BI, Excel

GitHub: [sivapatra600-lang](https://github.com/sivapatra600-lang)
