# TECHQUEST CAPSTONE PROJECT

# PROJECT 2: YEAR-OVER-YEAR RETAIL SALES TRENDS ANALYSIS

**A Python-Based Retail Data Analytics Project**

---

## 1. Project Overview

This project focuses on analysing historical retail transaction data to understand how sales performance changes over time. Using Python, the project examines revenue trends, order activity, average order value, seasonal patterns, product performance and country-level sales performance.

The analysis uses the **Online Retail II dataset** from the UCI Machine Learning Repository. It contains transaction records from a UK-based online retail business covering two years of trading activity.

The main purpose is to compare sales performance across different periods, identify growth and decline patterns, understand changes in customer purchasing activity, and develop practical recommendations that can support business planning and inventory decisions.

The project was completed using Python, with data analysis and visualisation documented through a Jupyter Notebook. A monthly sales trends dashboard was also developed in Python to present the time-based analysis.

## 2. Business Problem

Retail businesses generate large volumes of transaction data, but raw sales records do not automatically explain how a business is performing.

Without proper analysis, management may struggle to identify:

- Whether revenue is increasing or declining over time.
- Which months generate the highest and lowest sales.
- Whether order volumes are growing alongside revenue.
- How average order value changes across periods.
- Which products are improving, declining or maintaining consistent performance.
- Which countries contribute more or less to overall sales.
- Whether seasonal patterns influence customer purchasing behaviour.
- How historical sales trends can support inventory and business planning.

This project addresses these questions by transforming historical transaction records into meaningful sales performance insights.

## 3. Project Objectives

The project was designed to achieve the following objectives:

1. **Monthly Revenue Analysis:** Examine monthly revenue and identify changes in sales performance over time.
2. **Annual Revenue Analysis:** Compare revenue across the years represented in the dataset.
3. **Year-over-Year Performance:** Calculate revenue growth or decline between comparable periods.
4. **Order Volume Analysis:** Examine transaction and order activity across different months and years.
5. **Average Order Value:** Evaluate the average revenue generated per order and how it changes over time.
6. **Seasonal Sales Analysis:** Identify recurring sales patterns and periods of stronger or weaker performance.
7. **Product Performance Analysis:** Compare product revenue and sales quantities to identify products with improving, declining or consistent performance.
8. **Country Performance Analysis:** Compare sales contributions across countries and identify changes in market performance.
9. **Data Visualisation:** Communicate the results through Python charts and a monthly sales trends dashboard.
10. **Business Recommendations:** Translate the findings into practical recommendations for sales planning, product management and inventory decisions.

## 4. Dataset Source and Description

**Dataset:** Online Retail II

**Researcher:** Daqing Chen (2012)

**Source:** UCI Machine Learning Repository

**Dataset link:** https://archive.ics.uci.edu/dataset/502/online+retail+ii

The dataset contains approximately **1,067,371 transaction records**, covering the period:

- Start date: 1 December 2009
- End date: 9 December 2011

The dataset provides historical transaction information for a UK-based, non-store online retailer.

### Dataset fields

| Column | Description |
|---|---|
| Invoice | Transaction or invoice reference |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of units purchased |
| InvoiceDate | Date and time of the transaction |
| Price | Unit price of the product |
| Customer ID | Customer identification number |
| Country | Country associated with the transaction |

The dataset supports analysis of sales revenue, order activity, product performance, country performance and changes in sales over time.

## 5. Tools and Technologies Used

The project was completed using Python-based data analytics tools.

| Tool / Technology | Purpose |
|---|---|
| Python | Main programming language for data analysis |
| Jupyter Notebook | Development environment for documenting and executing the analysis |
| Pandas | Data loading, inspection, cleaning, transformation and aggregation |
| NumPy | Numerical operations and analytical calculations |
| Matplotlib | Data visualisation and presentation of sales trends |
| Python Dashboard | Presentation of monthly sales trends and performance indicators |

**Note:** This project was completed in Python. SQL/MySQL was not used as part of the completed analysis, and Power BI is not being presented as a completed deliverable.

## 6. Project Workflow

The project followed a structured data analytics workflow.

### Stage 1: Data Collection and Loading

- Obtained the Online Retail II dataset from the UCI Machine Learning Repository.
- Loaded the Excel workbook into the Python environment.
- Used Pandas to read the dataset and prepare it for inspection.
- Examined the available sheets and transaction records.

### Stage 2: Data Understanding and Inspection

Initial inspection was carried out to understand the structure and quality of the dataset.

The inspection covered:

- Dataset dimensions.
- Column names.
- Data types.
- Missing values.
- Duplicate records.
- Transaction dates.
- Product descriptions.
- Quantity and price fields.
- Country information.

### Stage 3: Data Cleaning and Preparation

The data preparation process focused on improving the reliability of the transaction records before analysis.

The cleaning workflow examined:

- Missing values.
- Duplicate transaction records.
- Invalid or inconsistent data types.
- Transaction date formatting.
- Quantity and price values.
- Cancelled transactions.
- Data consistency required for revenue and order calculations.

Cleaning decisions were made based on the dataset and the requirements of the analysis. The final notebook should be used as the source of truth for the exact number of records removed, retained or transformed.

### Stage 4: Data Transformation

The transaction data was prepared for time-based and business performance analysis.

The analytical preparation included:

- Extracting year information from transaction dates.
- Extracting month information.
- Organising transactions into monthly and annual periods.
- Calculating revenue from transaction quantities and unit prices.
- Aggregating transaction records to measure monthly and yearly performance.
- Preparing product-level and country-level summaries.
- Preparing comparable periods for year-over-year analysis.

### Stage 5: Exploratory Data Analysis (EDA)

Exploratory data analysis was used to understand the distribution of sales and identify patterns within the historical records.

The analysis examined revenue, order activity, average order value, monthly performance, product performance, country performance and seasonal behaviour.

## 7. Key Areas of Analysis

### 7.1 Monthly Revenue Analysis

Monthly revenue analysis examined how sales changed throughout the period covered by the dataset.

The analysis was used to:

- Identify high-performing months.
- Identify low-performing months.
- Examine changes in revenue from one month to another.
- Observe periods of increasing or declining sales.
- Understand the monthly sales pattern across the available years.

### 7.2 Annual Revenue Analysis

Annual revenue analysis compared the overall sales performance of the years represented in the dataset.

The purpose was to understand:

- Which year generated higher revenue.
- Whether annual revenue increased or declined.
- The scale of the difference between annual performance.
- What the comparison suggests about the business's overall sales direction.

### 7.3 Year-over-Year (YoY) Growth Analysis

Year-over-year analysis was used to compare performance across corresponding periods in different years.

The percentage change was calculated using:

**YoY Growth (%) = ((Current Period Revenue - Previous Period Revenue) / Previous Period Revenue) × 100**

A positive result indicates revenue growth, while a negative result indicates a decline.

This analysis helps distinguish actual changes in performance from ordinary month-to-month fluctuations.

### 7.4 Order Volume Analysis

Order volume analysis examined the number of transactions recorded across different months and years.

It helps determine:

- Whether transaction activity increased or decreased.
- Which periods recorded higher order volumes.
- Whether revenue changes occurred alongside changes in order activity.
- Whether the business generated more sales through increased order frequency or higher transaction value.

### 7.5 Average Order Value (AOV) Analysis

Average order value measures the average revenue generated per unique order.

**AOV = Total Revenue / Number of Unique Orders**

The analysis helps evaluate changes in average transaction value and provides additional context when interpreting revenue and order-volume trends.

### 7.6 Seasonal Sales Analysis

Seasonal analysis explored recurring patterns in sales activity.

The purpose was to identify periods of stronger and weaker sales and examine whether certain months consistently experienced changes in revenue or order activity.

These observations can help businesses plan promotional campaigns, stock availability and purchasing decisions around historical demand patterns.

### 7.7 Product Performance Analysis

Product-level analysis examined how individual products performed across the available sales periods.

The analysis considered:

- Revenue generated by products.
- Quantity sold.
- Changes in product performance over time.
- Products showing improving performance.
- Products experiencing declining performance.
- Products maintaining relatively consistent sales activity.

This helps distinguish products that generate high revenue from products that sell in high quantities.

It also provides useful information for product prioritisation and inventory planning.

### 7.8 Country Performance Analysis

Country-level analysis compared the sales performance of the different markets represented in the dataset.

The analysis examined:

- Revenue generated by each country.
- Differences in country-level sales contributions.
- Changes in country performance across periods.
- Markets showing growth or decline.
- Countries contributing more significantly to overall sales.

This provides a basis for understanding geographical sales distribution and identifying markets that may require additional attention.

## 8. Monthly Sales Trends Dashboard

A monthly sales trends dashboard was developed using Python.

The dashboard provides a visual way to explore monthly retail performance and communicate changes in sales over time.

It complements the detailed analysis by bringing the monthly trend information into a more accessible presentation.

**Dashboard deliverable:** Python-based monthly sales trends dashboard.

Add the dashboard screenshot to your repository's screenshots or visualisations folder and link it here.

Example:

`![Monthly Sales Trends Dashboard](screenshots/monthly_sales_trends_dashboard.png)`

## 9. Key Findings and Business Insights

The purpose of this section is to communicate the actual findings derived from the completed analysis.

The final repository documentation should report the results produced by the Python notebook, rather than assumptions about what the dataset might show.

The following findings should be documented using the actual analytical outputs:

1. **Revenue Performance:** Report total revenue and the annual revenue comparison.
2. **Monthly Performance:** Identify the strongest and weakest months by revenue.
3. **Year-over-Year Growth:** Report the calculated growth or decline between comparable years.
4. **Order Activity:** Explain the changes observed in order volume.
5. **Average Order Value:** Report the calculated AOV and relevant changes across periods.
6. **Seasonality:** Describe the seasonal patterns identified in the analysis.
7. **Product Performance:** Identify the products with the strongest, weakest, improving, declining or most consistent performance, according to the analysis.
8. **Country Performance:** Highlight the strongest and weakest markets and the changes observed across countries.

*The exact figures, rankings and conclusions should be taken from the completed notebook before publishing this section as a final results summary.*

## 10. Business Recommendations

The analysis is intended to support practical retail business decisions.

### Revenue and Sales Planning

Use monthly and annual revenue trends to understand business performance, identify weaker periods and plan sales activities around historical patterns.

### Inventory Management

Use product-level sales quantities and revenue to guide stock planning. Products with consistently strong demand may require closer stock monitoring, while declining products may need further investigation before additional stock is purchased.

### Seasonal Planning

Use historical seasonal patterns to plan purchasing, promotional campaigns and stock availability ahead of periods of stronger demand.

### Market Development

Use country-level performance to identify markets contributing significantly to revenue and markets that may offer opportunities for further growth.

### Order Value Improvement

Monitor average order value alongside order volume. This helps businesses distinguish between growth driven by more orders and growth driven by higher spending per order.

### Performance Monitoring

Use the monthly trends dashboard to make sales performance easier to monitor and communicate.

## 11. Project Deliverables

The project deliverables include:

- Original Online Retail II dataset reference.
- Python/Jupyter Notebook containing the analytical workflow.
- Data inspection and preparation work.
- Cleaned and transformed analytical data, where included in the repository.
- Monthly and annual revenue analysis.
- Year-over-year performance analysis.
- Order volume analysis.
- Average order value analysis.
- Seasonal sales analysis.
- Product performance analysis.
- Country performance analysis.
- Python-based monthly sales trends dashboard.
- Relevant charts and visualisations.
- Business insights and recommendations.
- Project documentation.

## 12. Dataset and File Size Note

The original Online Retail II workbook is relatively large. The dataset is available through the UCI Machine Learning Repository.

If the original workbook or processed dataset is too large for a normal GitHub browser upload, it does not need to be uploaded directly to the repository.

Instead:

- Provide the official UCI dataset link.
- Include the notebook and analysis documentation.
- Upload dashboard screenshots and relevant visualisations.
- Include smaller processed outputs where practical.
- Explain where to obtain the source dataset.

## 13. Project Limitations

The analysis is based on historical transaction records and reflects the information available in the dataset.

Some limitations to consider include:

- Historical performance does not guarantee future sales performance.
- Missing or incomplete transaction information may affect some analysis.
- Changes in sales may be influenced by factors not captured in the dataset.
- Country-level and product-level comparisons depend on the quality and completeness of the recorded transactions.
- Seasonal patterns identified in historical records should be interpreted in the context of the available observation period.

## 14. Conclusion

This project demonstrates how Python can be used to analyse real-world retail transaction data and turn historical records into meaningful business insights.

By examining monthly and annual revenue, year-over-year performance, order volume, average order value, seasonal patterns, product performance and country-level sales activity, the project provides a structured view of how retail sales change over time.

The Python-based monthly trends dashboard further supports the communication of sales performance and makes the analysis easier to interpret.

Overall, the project demonstrates the application of data cleaning, transformation, exploratory data analysis, business performance measurement and data visualisation to support informed retail business decisions.

---

**Project:** Year-over-Year Retail Sales Trends Analysis  
**Programme:** TechQuest Capstone Project  
**Dataset:** UCI Online Retail II  
**Primary Technology:** Python  
**Analysis Environment:** Jupyter Notebook  
**Dashboard:** Python-based Monthly Sales Trends Dashboard  
**Author:** Jane Chinyere
