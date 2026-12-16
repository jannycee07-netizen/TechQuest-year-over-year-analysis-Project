
TechQuest Academy Capstone Project Two
## Project 1: Online Retail Sales Performance Analysis

**Programme:** Data Analytics Capstone  
**Institution:** TechQuest Academy  
**Project:** Project 1  
**Prepared by:** Eze Jane Chinyere  
**Dataset:** UCI Online Retail Dataset  
**Analysis Period:** 1 December 2010 – 9 December 2011

---

## 1. Project Overview

This project focuses on analysing historical online retail transaction data to understand business sales performance, identify trends and generate insights that can support better business decisions.

The analysis examines revenue performance, order volume, average order value, seasonal sales patterns, product performance and country-level sales performance.

In addition to the core assignment objectives, I extended the project by developing a time-series forecasting model to estimate future daily revenue based on historical sales patterns.

The project demonstrates how data analytics can transform raw transaction records into meaningful business insights that support revenue monitoring, inventory planning, product evaluation and market development.

## 2. Business Problem

An online retail business generates transaction records whenever customers purchase products through its online store.

However, raw transaction records do not automatically explain how the business is performing.

The business needs to understand:

- How much revenue is being generated?
- Which months record the highest and lowest revenue?
- How many orders are being processed?
- What is the average value of each order?
- Which products contribute most to revenue and sales volume?
- Which countries generate the most revenue?
- Are there identifiable seasonal or weekly sales patterns?
- How can historical sales data support future revenue planning?

This project addresses these questions through data cleaning, exploratory data analysis, visualisation and predictive analytics.

## 3. Project Objectives

The project was designed around the following assignment objectives:

1. **Monthly Revenue Analysis:** Analyse monthly revenue trends and identify the months with the highest and lowest sales.

2. **Order Volume Analysis:** Examine the number of orders and understand transaction activity across the analysis period.

3. **Average Order Value (AOV):** Calculate the average revenue generated per order.

4. **Seasonal Sales Patterns:** Identify patterns in sales performance over time and examine changes in trading activity.

5. **Product Performance:** Analyse products based on revenue generated and quantities sold.

6. **Country Performance:** Identify the countries contributing the most to total revenue and sales volume.

7. **Business Recommendations:** Use the findings to provide recommendations that can support business performance, inventory planning and decision-making.

### Additional Project Extension

8. **Predictive Analytics:** Develop and evaluate a time-series forecasting model using historical daily revenue to generate a 30-day revenue forecast.

## 4. Dataset and Source

The project uses the **Online Retail Dataset** provided by the UCI Machine Learning Repository.

- Dataset: Online Retail
- Original file: `online_retail.xlsx`
- Original records: 541,909
- Original fields: 8
- Analysis period after cleaning: 1 December 2010 – 9 December 2011

**Dataset source:**

[UCI Machine Learning Repository – Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset contains transaction-level information, including:

| Column | Description |
|---|---|
| InvoiceNo | Transaction or invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of units purchased |
| InvoiceDate | Date and time of transaction |
| UnitPrice | Price per unit |
| CustomerID | Customer identification number |
| Country | Customer's country |

A new field, `Revenue`, was created during data preparation.

Revenue = Quantity × UnitPrice

## 5. Tools and Technologies

The following tools and Python libraries were used:

| Tool | Purpose |
|---|---|
| Google Sheets | Initial dataset inspection and spreadsheet review |
| Python | Data cleaning, transformation, analysis and forecasting |
| Jupyter Notebook | Interactive analysis and documentation |
| Pandas | Data manipulation, cleaning and aggregation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| Statsmodels | Time-series forecasting |

**Project scope clarification:** MySQL data import was attempted, but SQL analysis was not completed. Power BI was explored, but a final Power BI dashboard was not completed. They are not presented as completed project deliverables.

## 6. Project Methodology

The project followed a structured data analytics workflow.

### Step 1: Data Loading and Understanding

- Loaded the original Excel dataset.
- Examined the dataset structure and dimensions.
- Reviewed column names and data types.
- Inspected sample records.
- Identified the fields required for the analysis.

### Step 2: Data Cleaning and Preparation

The original dataset contained duplicate transactions, missing values, cancelled invoices and invalid transaction records.

The following cleaning activities were performed:

- Removed duplicate records.
- Replaced missing product descriptions with `Unknown`.
- Retained missing CustomerID values because customer identification was not required for every analysis.
- Created a Revenue column using Quantity multiplied by UnitPrice.
- Excluded cancelled invoices.
- Excluded records with zero or negative quantities.
- Excluded records with negative unit prices.

### Data Cleaning Summary

| Cleaning activity | Result |
|---|---:|
| Original records | 541,909 |
| Duplicate records removed | 5,268 |
| Records after duplicate removal | 536,641 |
| Cancelled invoice records identified and excluded | 9,251 |
| Zero/negative quantity records identified | 10,587 |
| Negative price records identified | 2 |
| Combined unique records excluded after duplicate removal | 10,589 |
| Final cleaned records | 526,052 |
| Final columns | 9 |

The exclusion categories overlap, so the combined number of unique excluded records is 10,589 rather than the sum of the individual category counts.

**Final dataset:** 526,052 rows × 9 columns.

The cleaned dataset was saved as `retail.csv`.

### Data Validation

After cleaning:

- No duplicate records remained.
- Missing CustomerID values were retained (133,320).
- Other cleaned columns had no missing values.
- No cancelled invoices remained.
- No nonpositive quantities remained.
- No negative unit prices remained.

## 7. Exploratory Data Analysis (EDA)

The exploratory analysis examined the overall sales performance and the key factors contributing to revenue.

### 7.1 Overall Sales Performance

The following key performance indicators were calculated:

| KPI | Result |
|---|---:|
| Total Revenue | £10,642,110.80 |
| Total Quantity Sold | 5,645,017 |
| Unique Orders | 20,726 |
| Average Order Value | £513.47 |

**Average Order Value calculation:**

Revenue was first summed for each invoice. The average of the resulting invoice totals was then calculated.

This ensures that AOV represents the average value of an order rather than the average value of an individual transaction line.

### 7.2 Monthly Revenue Analysis

Monthly revenue was calculated to understand how sales performance changed throughout the analysis period.

| Month | Revenue |
|---|---:|
| December 2010 | £821,452.73 |
| January 2011 | £689,811.61 |
| February 2011 | £522,545.56 |
| March 2011 | £716,215.26 |
| April 2011 | £536,968.49 |
| May 2011 | £769,296.61 |
| June 2011 | £760,547.01 |
| July 2011 | £718,076.12 |
| August 2011 | £757,841.38 |
| September 2011 | £1,056,435.19 |
| October 2011 | £1,151,263.73 |
| November 2011 | £1,503,866.78 |
| December 2011* | £637,790.33 |

**Key findings:**

- November 2011 recorded the highest monthly revenue at £1.50 million.
- February 2011 recorded the lowest monthly revenue at approximately £522,545.56.
- Revenue increased significantly between September and November.
- The late-year increase suggests a possible seasonal sales uplift.

*December 2011 is incomplete because the dataset ends on 9 December.*

### 7.3 Order Volume Analysis

Order volume was measured using the number of unique invoice numbers.

**Total unique orders: 20,726.**

This analysis provides an understanding of transaction activity across the business.

Order volume is an important performance measure because revenue growth can result from an increase in the number of orders, an increase in average order value, or both.

### 7.4 Average Order Value Analysis

The calculated Average Order Value was:

**£513.47**

This represents the average revenue generated per unique invoice.

Monitoring AOV alongside order volume helps businesses understand whether changes in revenue are driven by transaction frequency or the average value of customer orders.

### 7.5 Seasonal Sales Patterns

Daily revenue was examined to identify weekday trading patterns.

The dataset contained 305 dates with recorded sales across a continuous period of 374 calendar days.

A continuous daily revenue series was created, with zero values assigned to dates without recorded sales.

#### Average Daily Revenue by Weekday

| Weekday | Average Daily Revenue | Zero-revenue dates |
|---|---:|---:|
| Monday | £33,505.32 | 6 / 53 |
| Tuesday | £41,050.95 | 1 / 53 |
| Wednesday | £34,205.08 | 1 / 54 |
| Thursday | £40,727.64 | 1 / 54 |
| Friday | £34,027.23 | 4 / 54 |
| Saturday | £0.00 | 53 / 53 |
| Sunday | £15,222.47 | 3 / 53 |

**Key findings:**

- Saturday recorded zero revenue on all 53 Saturdays.
- This suggests that the business was likely closed or did not trade on Saturdays.
- Tuesday and Thursday recorded the highest average daily revenue.
- Sunday recorded lower average daily revenue than the other trading weekdays.

The Saturday pattern was particularly important when preparing the forecasting model.

Rather than interpreting every Saturday zero as a lack of customer demand, it was treated as a likely non-trading pattern.

### 7.6 Product Performance Analysis

Products were examined using two measures:

- Revenue generated.
- Quantity sold.

#### Top Products by Revenue

| Product | Revenue | Quantity |
|---|---:|---:|
| DOTCOM POSTAGE | £206,248.77 | 708 |
| REGENCY CAKESTAND 3 TIER | £174,156.54 | 13,862 |
| PAPER CRAFT, LITTLE BIRDIE | £168,469.60 | 80,995 |
| WHITE HANGING HEART T-LIGHT HOLDER | £104,284.24 | 37,584 |
| PARTY BUNTING | £99,445.23 | 18,287 |
| JUMBO BAG RED RETROSPOT | £94,159.81 | 48,375 |
| MEDIUM CERAMIC TOP STORAGE JAR | £81,700.92 | 78,033 |
| POSTAGE | £78,101.88 | 3,150 |
| Manual | £77,750.27 | 6,990 |
| RABBIT NIGHT LIGHT | £66,870.03 | 30,739 |

**Key findings:**

- DOTCOM POSTAGE recorded the highest revenue among the listed entries.
- PAPER CRAFT, LITTLE BIRDIE recorded the highest quantity sold among the listed entries.
- REGENCY CAKESTAND 3 TIER generated substantial revenue.
- Revenue performance and quantity performance do not always produce the same product ranking.

An important consideration is that DOTCOM POSTAGE, POSTAGE and Manual are service or adjustment-type entries rather than ordinary merchandise.

They should be separated from merchandise when making product assortment and inventory decisions.

### 7.7 Country Performance Analysis

Country-level analysis was conducted to identify the geographic markets contributing to revenue.

#### Selected Country Results

| Country | Revenue | Quantity | Orders |
|---|---:|---:|---:|
| United Kingdom | £9,001,744.09 | 4,718,327 | 18,784 |
| Netherlands | £285,446.34 | 200,937 | 95 |
| EIRE | £283,140.52 | 147,281 | 288 |
| Germany | £228,678.40 | 119,156 | 457 |
| France | £209,625.37 | 112,061 | 392 |
| Australia | £138,453.81 | 84,199 | 57 |
| Spain | £61,558.56 | 27,944 | 90 |
| Switzerland | £57,067.60 | 30,618 | 54 |
| Belgium | £41,196.34 | 23,237 | 98 |
| Sweden | £38,367.83 | 36,078 | 36 |
| Japan | £37,416.37 | 26,016 | 19 |
| Norway | £36,165.44 | 19,338 | 36 |
| Portugal | £33,683.05 | 16,231 | 58 |
| Finland | £22,546.08 | 10,704 | 41 |
| Singapore | £21,279.29 | 5,241 | 7 |

**Key findings:**

- The United Kingdom generated approximately 84.6% of total cleaned revenue.
- The Netherlands ranked second by revenue, narrowly ahead of EIRE.
- Germany and France were also significant European markets.
- Australia generated meaningful revenue despite having a comparatively small order count.

The UK is clearly the dominant market in the analysed dataset.

## 8. Predictive Analytics

Predictive analytics was added as an extension to the original assignment.

The objective was to use historical daily revenue to demonstrate how time-series forecasting can support future revenue planning.

### 8.1 Forecasting Preparation

The daily revenue series was prepared as follows:

- Dates with recorded sales: 305.
- Continuous calendar period: 374 days.
- Dates without recorded sales: 69.
- Training dataset: 344 days.
- Testing dataset: 30 days.

The data was divided chronologically:

**Training period:** 1 December 2010 – 9 November 2011.

**Testing period:** 10 November 2011 – 9 December 2011.

### 8.2 Forecasting Model

The model used was:

**Holt-Winters Exponential Smoothing**

Model configuration:

- Additive trend.
- Additive seasonality.
- Seasonal period: 7 days.

A seven-day seasonal period was selected to account for the weekday trading pattern identified during exploratory analysis.

### 8.3 Model Evaluation

The model was evaluated using:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- Mean Absolute Percentage Error (MAPE).

| Evaluation Metric | Initial Model | After Saturday Adjustment |
|---|---:|---:|
| MAE | £16,896.38 | £14,410.91 |
| RMSE | £30,349.89 | £29,576.74 |
| MAPE | 24.14% | Not calculated |

MAPE was calculated excluding zero-revenue test days because percentage error is undefined or unstable when actual revenue is zero.

The Saturday adjustment improved both MAE and RMSE.

### 8.4 Thirty-Day Revenue Forecast

The model generated a 30-day forecast for:

**10 December 2011 – 8 January 2012**

| Forecast Measure | Result |
|---|---:|
| Total Forecast Revenue | £2,483,160.20 |
| Average Daily Revenue | £82,772.01 |
| Maximum Daily Revenue | £114,121.23 |
| Minimum Daily Revenue | £0.00 |

Saturday forecasts were adjusted to zero based on the observed non-trading pattern.

**Important:** This is a historical illustrative forecast based on 2010–2011 transaction data. It is not a current forecast for a live business and should not be interpreted as a guaranteed revenue outcome.

## 9. Key Business Insights

The analysis produced the following important business insights:

1. **Revenue concentration:** The United Kingdom contributed approximately 84.6% of total cleaned revenue, showing a strong dependence on the UK market.

2. **Monthly performance:** November 2011 was the highest-performing full month, while February 2011 was the lowest-performing month.

3. **Late-year sales growth:** Revenue increased substantially between September and November, suggesting a possible seasonal demand pattern.

4. **Weekly trading behaviour:** All 53 Saturdays recorded zero revenue, indicating a likely non-trading day.

5. **Product performance:** Products with the highest revenue were not necessarily those with the highest sales quantities.

6. **Product classification:** Postage and manual adjustment entries affected the revenue ranking and should be separated from ordinary merchandise.

7. **International markets:** The Netherlands, EIRE, Germany, France and Australia were among the important markets outside the UK.

8. **Forecasting opportunity:** The weekly trading pattern provided a basis for incorporating seven-day seasonality into the forecasting model.

## 10. Business Recommendations

Based on the findings, the following recommendations were developed.

### 1. Improve Inventory Planning

Use historical product quantities and revenue to identify products that require consistent stock availability.

High-volume products such as PAPER CRAFT, LITTLE BIRDIE should receive attention when planning replenishment.

### 2. Plan Around Seasonal Demand

Investigate the increase in revenue between September and November.

Use additional years of transaction data to establish whether the late-year increase is a recurring seasonal pattern.

### 3. Strengthen Market Development

Maintain the UK as the primary market while assessing opportunities in the Netherlands, EIRE, Germany, France and Australia.

Further investigation should consider profitability, customer demand and the cost of serving each market.

### 4. Improve Product Performance Reporting

Separate merchandise from postage, manual entries and other service-related adjustments.

This will provide a more accurate understanding of the products driving actual merchandise sales.

### 5. Review Product Revenue and Quantity Together

Consider both revenue and quantity when making product decisions.

High-volume products may require different inventory strategies from products generating higher revenue per unit.

### 6. Account for Trading Days

Confirm the business operating calendar and account for non-trading days when analysing daily performance and preparing forecasts.

### 7. Monitor Core Sales KPIs

Track the following measures regularly:

- Total revenue.
- Order volume.
- Average Order Value.
- Product performance.
- Country performance.
- Monthly revenue trends.

These measures provide a broader view of sales performance and help identify changes that require attention.

### 8. Improve Forecasting with More Data

The forecasting exercise should be extended using more historical data and updated business records before being used for operational planning.

## 11. Project Limitations

The findings should be interpreted with the following limitations in mind:

- The dataset covers approximately one year, which is insufficient to confirm recurring annual seasonality across multiple years.
- December 2011 is incomplete and ends on 9 December.
- Missing CustomerID values were retained, limiting some forms of customer-level analysis.
- Saturday closure is inferred from the transaction pattern and should be confirmed against actual business operating records.
- Forecast evaluation was based on one 30-day testing period.
- The forecast covers a historical period in 2011–2012 and is not a current business forecast.
- Revenue does not represent profit because product costs, operating expenses and margins are not included in the dataset.

## 12. Conclusion

This project transformed raw online retail transaction data into a cleaned dataset suitable for business analysis.

Through exploratory data analysis, I examined overall sales performance, monthly revenue trends, order volume, average order value, weekday patterns, product performance and country contributions.

The analysis identified the United Kingdom as the dominant revenue market, November 2011 as the strongest full month, and Saturday as a likely non-trading day.

The predictive analytics extension demonstrated how historical daily revenue and weekly seasonality can be used to build, evaluate and adjust a time-series forecasting model.

Overall, the project demonstrates the value of combining data cleaning, exploratory analysis, visualisation and predictive analytics to generate insights that support better business decisions.


### Requirements

- Python 3
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Openpyxl

## 15. References

Chen, D. (2015). *Online Retail Dataset*. UCI Machine Learning Repository.

Dataset link:  
https://archive.ics.uci.edu/dataset/352/online+retail

**Project 1 — Online Retail Sales Performance Analysis**  
**Roar Nigeria Hub | Data Analytics Capstone**
