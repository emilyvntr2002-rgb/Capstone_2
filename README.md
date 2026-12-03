# EmporiUm Business Analysis with Python

## Project Overview
This project analyzes sales data for EmporiUm, a fictional bookstore that sells books, technology, art supplies, and other products.

The purpose of this analysis is to evaluate sales performance in Florida and Texas, identify purchasing trends, and develop data-driven marketing recommendations for the next quarter.

## Sales Territories
This analysis compares two territories within the South Region:
- Florida
- Texas

## Data Sources

This project uses five CSV files provided for the EmporiUm Business Analysis capstone:

1. [StoreSales.csv](StoreSales.csv) – Contains sales transaction records, including transaction dates, store IDs, product numbers, and sale amounts.
2. [StoreDetail.csv](StoreDetail.csv) – Contains store information, including store locations, states, and territory managers.
3. [Products.csv](Products.csv) – Contains product details used to analyze sales by product.
4. [ProductCategories.csv](ProductCategories.csv) – Contains product category and subcategory information.
5. [customer_list.csv](customer_list.csv) – Contains customer information used to identify top customers through rewards program IDs.

These datasets were imported into Python using Pandas and combined as needed to analyze Florida and Texas sales performance.


## Project Objectives
- Identify territory managers and store locations.
- Analyze monthly sales revenue.
- Identify top-performing stores.
- Identify top customers in each territory.
- Analyze monthly transactions and revenue by product category.
- Develop marketing recommendations for the next quarter.

## Data Preparation
Five CSV files were imported and explored using Pandas. The datasets were cleaned and combined to prepare them for analysis.

Data preparation included:
- Inspecting datasets and identifying missing values.
- Converting transaction dates into datetime format.
- Handling missing Rewards IDs.
- Combining sales, store, customer, and product information.

## Key Findings
- Technology & Accessories generated the highest revenue in both Florida and Texas.
- Florida generated more revenue than Texas across all six product categories.
- Miami was Florida's highest-revenue store.
- Beaumont was Texas's highest-revenue store.
- Customer purchasing behavior and monthly revenue trends were examined across both territories.

## Marketing Recommendations
Based on the analysis, the following strategies are recommended:
- Increase promotions for Technology & Accessories.
- Strengthen customer loyalty through targeted rewards and personalized promotions.
- Increase awareness of lower-revenue product categories.
- Investigate differences in store performance to identify opportunities for improvement.
- Monitor monthly revenue and transaction counts to measure promotional effectiveness.

## Tools Used
- Python
- Google Colab
- Pandas
- Matplotlib
- NumPy
- GitHub

## Project Notebook

[View the EmporiUm Business Analysis Notebook](ventura_sales_analysis.ipynb)

## 5-Minute Classroom Presentation

[View My EmporiUm Classroom Presentation](Capstone2%20Presentation.pptx)


## 10-Minute Project Demonstration

[Watch my EmporiUm Business Analysis Project Demonstration] 
(https://drive.google.com/file/d/1ToQ51VjCByEI_weI437ssUELyIudEjQF/view?usp=sharing)

