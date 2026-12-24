# Delivery Performance Analysis: DataCo Supply Chain

## Business Problem
Why are so many orders delivered late, and what can the company do to reduce late deliveries?

## Dataset
- **Source:** DataCo Smart Supply Chain dataset (Kaggle) - [https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis]
- **Size:** about 180,000 order items, 2015 to early 2018
- Each row is one order item, not one full order.

## Tools Used
- Excel: data cleaning, helper columns, pivot tables
- Power BI: Power Query, DAX measures, dashboard

## Method
1. Removed private columns (names, emails, passwords) and duplicate ID columns.
2. Added helper columns: Delay_Days, Late_Flag, Is_Late, Order_Month.
3. Removed canceled shipments (they were never delivered).
4. Built pivot tables by shipping mode, region and month.
5. Built a Power BI dashboard with DAX measures: Total Rows, Late Rows, Late %, Avg Delay Days.


## Key Insights
1. **57.3% of order items are delivered late** (98,977 items). Late orders are delayed by 1.6 days on average.
2. **Shipping mode is the main cause.** Late % by mode: First Class 100%, Second Class 79.8%, Same Day 47.9%, Standard Class 39.8%.
3. **The delivery promise is the problem.** First Class promises 1 day but takes 2. Second Class promises 2 days but takes about 4.
4. **Region and month do not explain it.** Late % stays between about 52% and 60% across regions, and between 55% and 59% every month.

## Recommendations
1. Change the delivery promise: 2 days for First Class and 4 days for Second Class, so customers see honest dates.
2. Or improve the carrier or process so First and Second Class really meet their promise.
3. Review Same Day orders, which are late almost half the time.
4. Do not invest in region-specific fixes, because the problem is the same everywhere.

## Limitations
- The data does not show why delays happen (carrier, weather, warehouse).
- Each row is an order item, so some orders are counted more than once.
- Data covers 2015 to early 2018 only.

## Files

- The full cleaned dataset (49 MB) is not included because of GitHub size limits.
  Download the original dataset from Kaggle. []
  and follow the steps in the Method section to reproduce the analysis.
- `OSCM_Delivery_Dashboard.pbix` - Power BI dashboard
- `analysis_summary.xlsx` - pivot table results
- `sample_data.csv` - first 1,000 rows of the cleaned data
  

