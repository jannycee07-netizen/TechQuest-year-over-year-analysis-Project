
# YEAR-OVER-YEAR RETAIL SALES TRENDS ANALYSIS
### TechQuest – Data Analytics Capstone Project 2

## Project Overview

This project analyses historical retail transaction data to understand how business performance changes over time. It focuses on comparing sales performance across two years, identifying revenue growth and decline, examining seasonal trends, and evaluating product and country performance.

The goal is to transform raw retail transaction data into meaningful business insights that can support better sales decisions, inventory planning, and business growth.

## Business Objectives

The project addresses the following objectives:

1. **Monthly and Annual Revenue Analysis:** Examine revenue trends across months and compare annual sales performance.
2. **Year-over-Year Analysis:** Identify revenue growth and decline between comparable periods.
3. **Order Volume Analysis:** Compare the number of orders across years to understand changes in customer purchasing activity.
4. **Seasonal Sales Patterns:** Identify seasonal trends and periods of higher or lower sales activity.
5. **Product Performance Analysis:** Identify products with improving, declining, or consistent sales performance.
6. **Country Performance Analysis:** Compare sales across countries and identify markets experiencing growth or decline.
7. **Business Recommendations:** Translate analytical findings into recommendations, particularly around inventory planning and sales strategy.

## Dataset

**Source:** UCI Machine Learning Repository – Online Retail II

**Original Dataset:** `online_retail_II.xlsx`

**Dataset Period:** 1 December 2009 – 9 December 2011

**Records:** Approximately 1,067,371 transactions.

The dataset contains retail transaction records from a UK-based online retailer.

### Key Dataset Columns

- Invoice: Transaction identification number.
- StockCode: Product identification code.
- Description: Product description.
- Quantity: Number of units purchased.
- InvoiceDate: Date and time of transaction.
- Price: Unit price of the product.
- Customer ID: Customer identification number.
- Country: Customer's country.

**Dataset Source:**  
https://archive.ics.uci.edu/dataset/502/online+retail+ii

## Tools and Technologies

The project workflow uses:

- **Google Sheets:** Initial data inspection and exploratory analysis.
- **Python:** Data cleaning, transformation, and analysis.
- **Jupyter Notebook:** Analytical workflow and visual presentation.
- **Pandas and NumPy:** Data manipulation and calculations.
- **Matplotlib:** Data visualisation.
- **MySQL:** Database management and SQL-based analysis.
- **Power BI:** Interactive dashboard development and business reporting.

## Analytical Approach

The analysis follows these stages:

1. Data inspection and understanding.
2. Data cleaning and preparation.
3. Revenue calculation and KPI development.
4. Monthly and annual sales analysis.
5. Year-over-year performance comparison.
6. Order volume analysis.
7. Seasonal trend identification.
8. Product-level performance comparison.
9. Country-level performance analysis.
10. Business insights and recommendations.

## Key Performance Indicators

The analysis focuses on the following business metrics:

- Total Revenue
- Monthly Revenue
- Annual Revenue
- Year-over-Year Revenue Growth
- Total Orders
- Order Volume Growth
- Average Order Value (AOV)
- Product Revenue and Quantity Sold
- Country-Level Revenue

**Year-over-Year Growth Formula:**

YoY Growth (%) = ((Current Year Revenue - Previous Year Revenue) / Previous Year Revenue) × 100

**Average Order Value Formula:**

AOV = Total Revenue / Number of Orders

## Business Insights and Recommendations

The findings from this analysis will be used to identify:

- Periods of strong and weak sales performance.
- Changes in revenue and order volume between years.
- Seasonal demand patterns that may influence inventory decisions.
- Products with increasing or declining sales performance.
- Countries with strong sales performance and potential growth opportunities.

Recommendations will be based on the actual analytical findings, with particular attention to inventory planning, product availability, and market performance.

## Project Deliverables

- Cleaned retail dataset.
- Python analysis notebook.
- Exploratory data analysis and visualisations.
- SQL analysis and queries.
- Power BI interactive dashboard.
- Project documentation and business recommendations.

## Limitations and Considerations

- The final period ends on 9 December 2011, so December 2011 is incomplete.
- Year-over-year comparisons should use equivalent periods where possible.
- Returns and cancelled transactions must be considered during data preparation.
- Missing customer identifiers may limit customer-level analysis.
- Revenue does not represent profit because operating costs are not included in the dataset.

## Conclusion

This project demonstrates the application of data analytics to retail business performance evaluation. By combining historical sales analysis, year-over-year comparisons, data visualisation, and business interpretation, the project aims to provide actionable insights that support informed business decisions.


**Project:** Roar Nigeria Hub Data Analytics Capstone – Project 2  
**Dataset:** UCI Online Retail II  
**Focus:** Year-over-Year Retail Sales Trends Analysis
****
