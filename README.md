# E-commerce Data Analytics Project

## 1. Project Overview

### Objective

The objective of this project is to analyze e-commerce behavioral data to understand customer engagement, product performance, purchasing activity, customer retention, and order trends.

The project uses Python for data analysis and visualization to identify patterns in customer behavior and generate actionable business insights.

### Business Questions

This project aims to answer the following questions:

1. How do visitors interact with the e-commerce platform?
2. How many visitors view products, add products to their carts, and complete purchases?
3. What proportion of visitors return on multiple calendar days?
4. How does customer activity change across monthly retention cohorts?
5. Which products receive the most views and purchase events?
6. How many transaction records correspond to unique orders?
7. How does order activity change daily and monthly?
8. What trends become visible when daily order counts are smoothed using a seven-day moving average?

### Tools and Technologies


* **Python:** Data analysis and manipulation.
* **pandas:** Data cleaning and analysis.
* **NumPy:** Numerical operations.
* **Matplotlib:** Data visualization.
* **Power BI:** Interactive dashboard development and business reporting.
* **DAX:** Calculated measures and analytical metrics.
* **Jupyter Notebook:** Interactive analysis.
* **Visual Studio Code:** Project development environment.

---

## 2. Dataset Overview

### Dataset Description

The dataset contains historical e-commerce behavioral events recorded in 2015.

Each record represents a recorded interaction, such as viewing a product, adding a product to a cart, or completing a transaction.

The dataset supports the analysis of visitor behavior, product engagement, purchasing activity, and retention.

### Key Columns

| Column          | Description                                      |
| --------------- | ------------------------------------------------ |
| `timestamp`     | Timestamp of the recorded event                  |
| `visitorid`     | Identifier assigned to a visitor                 |
| `event`         | Type of event recorded                           |
| `itemid`        | Identifier of the product involved               |
| `transactionid` | Identifier associated with a transaction         |
| `activity_date` | Calendar date extracted from the event timestamp |

### Event Types

The dataset contains three primary event types:

| Event         | Description                                       |
| ------------- | ------------------------------------------------- |
| `view`        | A visitor viewed a product                        |
| `addtocart`   | A visitor added a product to the cart             |
| `transaction` | A purchase-related transaction event was recorded |

### Analytical Considerations

* A visitor can generate multiple events.
* A visitor can interact with multiple products.
* A transaction ID can appear in multiple transaction records when an order contains multiple product records.
* Unique visitors, event records, transaction records, and unique orders are different metrics.
* Historical behavioral data does not necessarily include product prices, revenue, profit, acquisition channels, or complete customer information.

## Data Quality Analysis

Data quality checks were performed to assess missing values and duplicate records before proceeding with the analysis.

### 1. Missing Values Analysis

The dataset contains 2,733,184 missing values in the `transactionid` column, representing 99.19% of all records.

Further investigation revealed that:

* All **view** events have missing transaction IDs.
* All **add-to-cart** events have missing transaction IDs.
* All **transaction** events have valid transaction IDs.

**Finding:** The missing transaction IDs are consistent with the event structure. No values were filled in, and no records were removed based on this check.

### 2. Duplicate Records Analysis

A duplicate-record check was performed to identify rows that were identical across all columns.

* **Total duplicate rows:** 0
* **Duplicate percentage:** 0.00%
* **Cleaning action:** None required.

**Finding:** No completely duplicated rows were detected. All records were retained for subsequent analysis. This check does not rule out other forms of duplication, such as repeated visitor IDs or transaction IDs, which may be legitimate.

### 3. Event Type Validation

The dataset was checked for unique event categories and unexpected values.

The following event types were identified:

| Event Type  | Number of Records |
| ----------- | ----------------: |
| View        |         2,664,218 |
| Add to Cart |            68,966 |
| Transaction |            22,457 |
| **Total**   |     **2,755,641** |

**Finding:** The dataset contains three expected event types: `view`, `addtocart`, and `transaction`. No unexpected event categories were identified, so no corrections were required.

### 4. Date Range Validation

The timestamps were examined to determine the observation period covered by the dataset.

* **First recorded event:** May 3, 2015, at 03:00:04
* **Last recorded event:** September 18, 2015, at 02:59:47
* **Unique activity dates:** 139
* **Observation period:** May–September 2015

**Finding:** The dataset covers approximately four and a half months of e-commerce activity. September may be an incomplete observation period, so monthly comparisons and retention analysis for the latest cohort should be interpreted cautiously.

### 5. Calendar Date Completeness

The dataset was checked for calendar dates with no recorded activity between the first and last recorded events.

* **Expected calendar dates:** 139
* **Recorded activity dates:** 139
* **Dates with no recorded events:** 0

**Finding:** Every calendar date in the observation period contains at least one recorded event. No missing calendar dates were identified. However, dates with activity may still have zero purchases, so daily order analysis should explicitly represent zero-order days when calculating moving averages.

---

## 3. Customer Behavior Analysis

### Objective

Analyze the number of unique visitors engaging in different e-commerce activities.

### Results

| Event Type                                   | Unique Visitors | Percentage of All Visitors |
| -------------------------------------------- | --------------: | -------------------------: |
| Product views                                |       1,404,179 |                     99.76% |
| Add to cart                                  |          37,722 |                      2.68% |
| Transactions                                 |          11,719 |                      0.83% |
| **Total unique visitors across the dataset** |   **1,407,580** |                **100.00%** |

**Note:** The event-specific visitor groups overlap. A visitor may view products, add products to a cart, and complete a transaction.

### Key Findings

1. Product viewing was the most common recorded activity.
2. Approximately 2.68% of all unique visitors performed an add-to-cart event.
3. Approximately 0.83% of all unique visitors completed at least one transaction.
4. The differences between event-specific visitor counts highlight opportunities to investigate browsing, cart activity, and purchasing behavior.

### Business Recommendations

* Investigate products that attract views but receive relatively few cart additions.
* Examine potential barriers between adding products to a cart and completing purchases.
* Analyze visitor behavior across product categories if category information is available.
* Use a sequential, visitor-level funnel analysis to evaluate progression through the purchase journey.

### Limitations

The percentages represent unique visitors associated with each event type, divided by all unique visitors in the dataset.

They are not mutually exclusive and should not be interpreted as sequential conversion rates.

### Conclusion

Product browsing accounts for a large proportion of observed visitor activity. Further analysis of customer journeys can help identify opportunities to improve engagement and purchasing behavior.

---

## 4. Event Distribution Analysis

### Objective

Analyze the distribution of product views, add-to-cart events, and transaction events to understand the composition of recorded platform activity.

### Event Summary

| Event Type    | Total Events | Percentage of Total Events |
| ------------- | -----------: | -------------------------: |
| Product views |    2,664,218 |                     96.68% |
| Add to cart   |       68,966 |                      2.50% |
| Transactions  |       22,457 |                      0.81% |

Percentages may not total exactly 100% because of rounding.

### Key Findings

1. Product views account for approximately 96.68% of recorded events.
2. Add-to-cart events account for approximately 2.50% of recorded events.
3. Transaction events account for approximately 0.81% of recorded events.
4. Browsing events substantially outnumber cart and transaction events.

### Business Recommendations

* Improve product pages with clear descriptions and useful product images.
* Investigate potential barriers that prevent interested visitors from adding products to their carts.
* Examine checkout usability and possible purchase abandonment.
* Analyze customer journeys to understand how visitors move between event types.

### Analytical Limitations

Event percentages represent the share of total recorded events, not the percentage of visitors who convert.

Visitors can generate multiple events, and the same visitor may perform multiple event types. Consequently, event distribution percentages should not be interpreted as conversion rates.

### Conclusion

Product views dominate the recorded event distribution. A more detailed analysis of customer journeys can help identify where additional investigation may be useful.

---

## 5. Repeat Visitor Analysis

### Objective

Identify visitors who interacted with the e-commerce platform on one calendar day versus multiple calendar days.

### Methodology

1. Extracted the calendar date from each event timestamp.
2. Grouped records by visitor ID.
3. Counted the number of distinct calendar days on which each visitor was active.
4. Classified visitors active on one calendar day as one-time visitors.
5. Classified visitors active on more than one calendar day as repeat visitors.

### Results

| Visitor Type       | Unique Visitors |  Percentage |
| ------------------ | --------------: | ----------: |
| One-time visitors  |       1,263,811 |      89.79% |
| Repeat visitors    |         143,769 |      10.21% |
| **Total visitors** |   **1,407,580** | **100.00%** |

### Key Findings

1. One-time visitors account for approximately 89.79% of the analyzed visitor population.
2. Repeat visitors account for approximately 10.21%.
3. Most visitors were recorded as active on only one calendar day.
4. The results provide a starting point for investigating repeat engagement and customer retention.

### Business Recommendations

* Investigate which products and categories attract repeat visitors.
* Explore relevant personalized product recommendations.
* Evaluate loyalty programs and appropriate re-engagement campaigns.
* Analyze repeat purchasing separately to determine whether returning visitors become repeat buyers.

### Analytical Limitations

* Classification is based on distinct calendar days, not sessions.
* A repeat visitor is not necessarily a repeat purchaser.
* Visitors may return outside the available observation period.
* Anonymous visitor IDs may not identify the same person across multiple devices.

### Conclusion

Most visitors in the dataset were active on one calendar day. Further analysis of repeat engagement and purchasing behavior could help identify opportunities to improve customer retention.

---

## 6. Customer Retention Analysis

### Objective

Analyze whether visitors return to the e-commerce platform in subsequent months.

### Methodology

1. Identified each visitor's first recorded activity month.
2. Grouped visitors into cohorts based on their first-seen month.
3. Counted unique visitors from each cohort who were active in subsequent months.
4. Calculated monthly retention percentages.
5. Visualized retention rates using a cohort retention table or heatmap.

### Retention Rate Formula

$$
\text{Retention Rate (\%)} =
\frac{\text{Visitors from a cohort active in a given month}}
{\text{Total visitors in that cohort}}
\times 100
$$

### Cohort Retention Results

The following table shows the observed retention rates from the cohort analysis.

| First Activity Month | May 2015 | June 2015 | July 2015 | August 2015 | September 2015 |
| -------------------- | -------: | --------: | --------: | ----------: | -------------: |
| May 2015             |  100.00% |     4.76% |     2.86% |       1.89% |          1.05% |
| June 2015            |    0.00% |   100.00% |     4.23% |       2.02% |          0.96% |
| July 2015            |    0.00% |     0.00% |   100.00% |       3.08% |          1.09% |
| August 2015          |    0.00% |     0.00% |     0.00% |     100.00% |          2.43% |
| September 2015       |    0.00% |     0.00% |     0.00% |       0.00% |        100.00% |

**Interpretation:** The diagonal represents each cohort's initial activity month. Subsequent columns show the percentage of that cohort active in later months.

A displayed value of 0% before a cohort's first month represents a period before the cohort existed, rather than actual customer churn.

### Key Findings

* The May 2015 cohort had a next-month retention rate of 4.76%.
* The June 2015 cohort had a next-month retention rate of 4.23%.
* The July 2015 cohort had a next-month retention rate of 3.08%.
* The August 2015 cohort had a next-month retention rate of 2.43%.
* For the May cohort, observed activity declined from 4.76% in June to 1.05% in September.

### Business Recommendations

1. Investigate why visitors do not return after their first recorded activity.
2. Explore relevant personalized product recommendations and re-engagement campaigns.
3. Analyze repeat purchases separately from repeat browsing.
4. Compare retention across visitor segments and acquisition channels, if suitable data is available.

### Limitations

* This analysis measures repeat visitor activity, not necessarily repeat purchases.
* Visitors may return outside the available observation period.
* The most recent cohorts have shorter observation windows.
* The September observation period may be incomplete.
* The observed retention differences do not establish why visitors return less frequently.

### Conclusion

The observed cohorts show low month-to-month visitor retention. Further investigation into repeat engagement and purchasing behavior could help identify opportunities to improve customer retention.

---

## 7. Purchase Funnel Analysis

### Objective

Analyze visitor progression through three stages of the e-commerce purchase journey:

1. Product viewing.
2. Adding a product to the cart.
3. Completing a purchase.

### Funnel Results

| Funnel Metric                                 |  Visitors |
| --------------------------------------------- | --------: |
| Total unique product viewers                  | 1,404,179 |
| Viewers who viewed before adding to cart      |    32,272 |
| Visitors completing all three stages in order |     9,682 |

### Conversion Metrics

| Metric                            |   Rate |
| --------------------------------- | -----: |
| View-to-cart rate                 |  2.30% |
| Ordered cart-to-purchase rate     | 30.00% |
| Overall ordered funnel conversion |  0.69% |

### Formulas

**View-to-cart rate**

$$
\frac{32,272}{1,404,179}\times100
\approx 2.30\%
$$

**Cart-to-purchase rate**

$$
\frac{9,682}{32,272}\times100
\approx 30.00\%
$$

**Overall ordered funnel conversion**

$$
\frac{9,682}{1,404,179}\times100
\approx 0.69\%
$$

### Key Findings

1. A relatively small proportion of unique product viewers progressed to the add-to-cart stage.
2. Among the visitors counted in the ordered cart-to-purchase calculation, approximately 30% completed the full funnel.
3. The overall ordered funnel conversion rate was approximately 0.69%.

### Business Recommendations

* Investigate product pages with high views but relatively low cart engagement.
* Examine product pricing, availability, descriptions, and user experience.
* Investigate potential friction between cart activity and completed purchases.
* Analyze funnel performance across products and visitor segments where possible.

### Analytical Limitations

* Funnel rates depend on the event-sequencing logic used to identify qualifying visitors.
* The calculations describe observed visitor journeys within the available dataset.
* Event records do not necessarily identify complete shopping sessions.
* The funnel does not establish why visitors abandon the purchasing process.

### Conclusion

The purchase funnel identifies substantial differences in visitor counts across the stages of the purchasing journey. Improving the understanding of these transitions may help identify opportunities for further conversion analysis.

---

## 8. Product Performance Analysis

### Objective

Identify products with high viewing activity, strong cart engagement, and high purchase-event counts.

### Methodology

1. Grouped product-view events by product ID.
2. Calculated total views and unique visitors for each product.
3. Grouped add-to-cart events by product ID.
4. Grouped transaction events by product ID.
5. Combined the results into a product performance table.
6. Calculated descriptive cart-addition-to-view and purchase-event-to-view ratios.
7. Visualized the top 10 products by purchase-event count.

### Top 10 Products by Views

| Product ID | Total Views | Unique Viewers | Cart Additions | Purchase Events |
| ---------- | ----------: | -------------: | -------------: | --------------: |
| 187946     |       3,410 |          2,911 |              2 |               0 |
| 461686     |       2,538 |          1,379 |            304 |             133 |
| 5411       |       2,325 |          2,078 |              9 |               0 |
| 370653     |       1,854 |          1,577 |              0 |               0 |
| 219512     |       1,740 |          1,358 |             48 |              12 |
| 298009     |       1,642 |          1,342 |              0 |               0 |
| 96924      |       1,633 |          1,359 |              0 |               0 |
| 309778     |       1,565 |          1,053 |             48 |              15 |
| 257040     |       1,531 |            979 |             89 |              27 |
| 384302     |       1,528 |          1,143 |             65 |              15 |

### Top 10 Products by Purchase Events

| Product ID | Total Views | Cart Additions | Purchase Events | Cart-Addition-to-View Ratio | Purchase-Event-to-View Ratio |
| ---------- | ----------: | -------------: | --------------: | --------------------------: | ---------------------------: |
| 461686     |       2,538 |            304 |             133 |                      11.98% |                        5.24% |
| 119736     |         752 |             44 |              97 |                       5.85% |                       12.90% |
| 213834     |         293 |             17 |              92 |                       5.80% |                       31.40% |
| 312728     |         947 |            161 |              46 |                      17.00% |                        4.86% |
| 7943       |       1,346 |             97 |              46 |                       7.21% |                        3.42% |
| 445351     |         939 |             89 |              45 |                       9.48% |                        4.79% |
| 48030      |         986 |             95 |              41 |                       9.63% |                        4.16% |
| 248455     |         575 |             52 |              38 |                       9.04% |                        6.61% |
| 420960     |         795 |             60 |              38 |                       7.55% |                        4.78% |
| 17478      |         631 |             72 |              37 |                      11.41% |                        5.86% |

### Key Findings

* Product **461686** recorded the highest purchase-event count among the analyzed products, with 133 purchase events.
* Product **312728** had the highest cart-addition-to-view event ratio among the top 10 purchased products, at 17.00%.
* Product **213834** recorded 92 purchase events from 293 view events, producing a purchase-event-to-view ratio of 31.40%.
* Product **187946** attracted 3,410 views but recorded only two cart additions and no purchase events in the combined product table.

### Business Recommendations

1. Investigate product pages with high viewing activity but few cart additions.
2. Examine products with strong cart engagement to identify potential merchandising opportunities.
3. Validate transaction records and event-tracking behavior before interpreting event ratios as conversion rates.
4. Use customer-level funnel analysis to measure how many visitors progress from viewing a product to adding it to a cart and completing a purchase.

### Analytical Limitations

* Purchase-event counts represent transaction event records, not necessarily unique orders.
* The event ratios are descriptive measures, not customer-level conversion rates.
* Views and purchase events may represent different visitors or different stages of their journeys.
* Product IDs do not provide product names or categories without an additional product information table.

### Conclusion

Product performance varies considerably across the catalog. Analyzing views, cart additions, and purchase events together helps identify strong performers and products that may warrant further investigation.

---

## 9. Transaction Analysis

### Objective

Distinguish transaction event records from unique orders and examine the number of product transaction records associated with each order.

### Key Findings

| Metric                                                | Result |
| ----------------------------------------------------- | -----: |
| Total transaction event records                       | 22,457 |
| Unique transaction IDs                                | 17,672 |
| Transaction IDs missing                               |      0 |
| Average transaction records per order                 |   1.27 |
| Maximum transaction records associated with one order |     31 |

### Methodology

1. Filtered the dataset to include transaction events.
2. Counted the total transaction records.
3. Counted unique transaction IDs.
4. Checked for missing transaction IDs.
5. Grouped transaction records by transaction ID.
6. Calculated the average number of product transaction records per order.

### Key Findings

1. The dataset contains 22,457 transaction event records.
2. There are 17,672 unique transaction IDs.
3. No transaction event records have missing transaction IDs.
4. The average number of product transaction records per order is approximately 1.27.
5. The order with the most transaction records contains 31 records.

### Business Insights

* Counting transaction event records as orders would overestimate the number of unique orders.
* Transaction records provide an initial view of order composition.
* Orders containing unusually large numbers of transaction records may warrant further investigation.

### Business Recommendations

* Use unique transaction IDs when counting orders.
* Investigate orders with unusually high numbers of product transaction records.
* Examine basket composition if the data supports reliable product-level identification.
* Combine transaction information with product prices and quantities if financial analysis is required.

### Analytical Limitations

Product transaction records are not necessarily distinct products or quantities purchased.

The dataset does not provide sufficient information in this analysis to establish order revenue, profit, or the monetary value of larger orders.

### Conclusion

Distinguishing transaction records from unique orders improves the reliability of e-commerce reporting. Analyzing records per order provides an initial understanding of order composition.

---

## 10. Monthly Order Trend Analysis

### Objective

Examine monthly order activity and identify changes in the number of unique orders over time.

### Monthly Results

| Month          | Unique Orders | Month-on-Month Change |
| -------------- | ------------: | --------------------: |
| May 2015       |         3,687 |                     — |
| June 2015      |         4,037 |                +9.50% |
| July 2015      |         4,441 |               +10.00% |
| August 2015    |         3,660 |               -17.59% |
| September 2015 |         1,847 |               -49.54% |

### Methodology

1. Filtered transaction events.
2. Extracted the month from each transaction timestamp.
3. Grouped transaction records by month.
4. Counted unique transaction IDs in each month.
5. Calculated month-on-month percentage changes.
6. Visualized the monthly order trend using a line chart.

### Key Findings

* **July 2015** recorded the highest monthly order count, with 4,441 unique orders.
* Order activity increased from 3,687 in May to 4,441 in July.
* Orders declined to 3,660 in August, approximately 17.59% lower than July.
* September recorded 1,847 unique orders, the lowest monthly total among the months analyzed.

### Business Insights

1. July was the strongest month for recorded order activity during the analyzed period.
2. Order counts increased between May and July.
3. The decline in August warrants further investigation.
4. September's lower total may be affected by incomplete data coverage.

### Business Recommendations

* Investigate possible explanations for the change in order counts between July and August.
* Examine daily patterns within months to identify periods of unusually high or low activity.
* Compare order trends with traffic and product engagement if additional data is available.
* Verify observation-period completeness before drawing conclusions about September.

### Analytical Limitations

* These figures represent unique transaction IDs, not revenue or profit.
* The dataset covers a historical period in 2015.
* September may not represent a complete calendar month.
* Monthly order counts alone cannot establish why order activity changed.

### Conclusion

Monthly order analysis reveals changes in recorded order activity across the observation period. Comparing order counts over time helps identify periods that warrant further investigation.

---

## 11. Daily Order Trend Analysis

### Objective

Analyze daily order volumes to identify the busiest and quietest transaction dates and understand fluctuations in order activity.

### Methodology

1. Filtered the dataset to include transaction events.
2. Extracted the calendar date from each transaction timestamp.
3. Grouped transaction records by date.
4. Counted unique transaction IDs for each date.
5. Visualized daily order counts using a line chart.

### Key Findings

* **Busiest observed day:** June 16, 2015, with 217 unique orders.
* **Quietest observed day:** September 18, 2015, with 11 unique orders.
* **First recorded transaction date:** May 3, 2015, with 70 unique orders.
* The difference between the highest and lowest observed daily order counts was 206 orders.

### Business Interpretation

Daily order analysis helps identify fluctuations in purchasing activity and provides a foundation for monitoring order trends.

Unusually high or low values may warrant further investigation, but the data alone does not explain their causes.

### Business Recommendations

* Investigate dates with unusually high or low order counts.
* Compare daily order patterns with monthly trends.
* Check for missing dates and incomplete observation periods.
* Explore additional traffic or promotional data if available to investigate possible explanations.

### Analytical Limitations

* The dataset covers a historical period in 2015.
* Incomplete data coverage may affect comparisons involving the beginning or end of the observation period.
* The lowest observed daily count does not necessarily indicate the lowest underlying customer demand.
* Daily order counts do not establish why order volumes changed.

### Conclusion

The analysis identified June 16, 2015, as the busiest observed transaction date and September 18, 2015, as the quietest. The daily trend chart provides a way to examine variations in order activity throughout the observation period.

---

## 12. Seven-Day Moving Average Analysis

### Objective

Smooth daily order fluctuations to make the underlying order trend easier to interpret.

### Methodology

1. Sorted daily order counts chronologically.
2. Calculated a rolling mean over seven consecutive daily observations.
3. Compared actual daily orders with the seven-day moving average using a line chart.

### Selected Results

| Date         | Daily Orders | Seven-Day Moving Average |
| ------------ | -----------: | -----------------------: |
| May 9, 2015  |           48 |                   131.86 |
| May 12, 2015 |          149 |                   113.57 |
| May 17, 2015 |          133 |                   134.29 |

### Key Findings

### Key Findings

* The first available seven-day moving average was approximately 131.86 orders per day on May 9, 2015.
* The moving average decreased to approximately 113.57 orders per day on May 12, 2015.
* By May 17, 2015, it had increased to approximately 134.29 orders per day.
* The seven-day moving average smooths daily fluctuations and helps reveal underlying order trends.

### Business Interpretation

A moving average reduces the impact of short-term fluctuations and helps analysts identify broader changes in order activity.

It can support trend monitoring and provide context for unusually high or low daily order counts.

### Business Recommendations

* Use the moving average alongside actual daily order counts.
* Investigate sustained increases or decreases in order activity.
* Compare the smoothed daily trend with monthly order counts.
* Check data completeness before interpreting the trend.

### Analytical Limitations

* The moving average describes historical patterns and does not predict future orders.
* The calculation requires seven consecutive daily observations for each full rolling window.
* If calendar dates are missing, seven observations may not represent seven consecutive calendar days.
* The first six observations do not have a moving average because seven observations are required.

### Conclusion

The seven-day moving average provides a smoother view of daily order activity and complements the daily order trend chart.

---

## 13. Overall Business Insights

The combined analysis provides several observations about the historical e-commerce dataset.

### 13.1 Visitor Engagement

Product views account for most recorded events. This establishes browsing as the most frequently observed activity and provides a starting point for analyzing customer journeys.

### 13.2 Repeat Activity and Retention

Approximately 10.21% of unique visitors were active on more than one calendar day. The cohort analysis also shows low observed month-to-month activity retention.

These findings suggest that repeat engagement deserves further investigation, although they do not establish the causes of customer behavior.

### 13.3 Product Performance

Product performance differs across viewing, cart-addition, and purchase-event counts.

Some products receive substantial viewing activity but relatively few cart additions. Others record comparatively high purchase-event counts.

These differences can guide further investigation into product engagement and merchandising.

### 13.4 Order Activity

The dataset contains 17,672 unique transaction IDs across 22,457 transaction event records.

Monthly and daily analyses identify periods of higher and lower observed order activity. Incomplete observation periods should be checked before interpreting apparent declines.

### 13.5 Analytical Opportunities

Further investigation could include:

* Customer-level conversion analysis.
* Repeat-purchase analysis.
* Product-level funnel analysis.
* Basket composition analysis.
* Data quality and missing-date checks.
* Revenue and profit analysis, if suitable financial data becomes available.
* Segmentation by product category, acquisition channel, or customer characteristics, if those fields are available.

---
## 14. Power BI Dashboard

An interactive Power BI dashboard was developed to present the key findings from the e-commerce customer behaviour analysis.

### Dashboard Features

- **KPI Cards:** Overview of total events, unique visitors, product views, add-to-cart events, transaction events, and unique orders.
- **Customer Event Distribution:** Visual representation of product views, add-to-cart events, and transactions.
- **Monthly Order Trends:** Analysis of monthly unique orders.
- **Daily Active Visitor Trends:** Tracking visitor activity over time.
- **Conversion Funnel:** Analysis of the customer journey from product viewing to cart addition and purchase.
- **Visitor Segmentation:** Comparison of one-time and repeat visitors.
- **Top 10 Most Viewed Items:** Identification of the most frequently viewed item IDs.

### Dashboard Preview

![Retailrocket Power BI Dashboard](powerbi/Retailrocket_Dashboard.png)

### Power BI File

[Download the Power BI Dashboard](powerbi/Retailrocket_Dashboard.pbix)

## 15.Machine Learning – Purchase Prediction

A machine learning component was developed to predict whether an active visitor would make a purchase within the next 7 days based on their previous 30 days of activity.

### Objective
Identify potential purchasers using historical browsing, cart and transaction behaviour.

### Dataset Preparation
- Generated 15 weekly visitor snapshots.
- Used a 30-day observation window.
- Defined a 7-day purchase prediction window.
- Created 8 behavioural features.
- Target variable: `purchase_next_7_days`.

### Models Developed
1. Logistic Regression
2. Random Forest Classifier

### Model Evaluation

Both models were evaluated on a chronological, held-out test period.

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Precision | 20.40% | 36.97% |
| Recall | 15.71% | 16.86% |
| F1-Score | 0.1775 | 0.2316 |
| ROC-AUC | 0.8796 | 0.8619 |
| PR-AUC | 0.0711 | 0.1396 |

### Key Findings
- Random Forest achieved a higher PR-AUC and F1-score.
- Logistic Regression achieved a slightly higher ROC-AUC.
- Days since last activity was the most influential feature in the Random Forest model.
- Browsing and cart activity contributed important purchase-prediction signals.

### Tools and Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and Jupyter Notebook.

### Limitations
The dataset is highly imbalanced, and both models have limited recall. Predictions should therefore be treated as exploratory rather than reliable customer targeting decisions.

## 16. Project Limitations

The analysis has several limitations that should be considered when interpreting the findings.

### Historical Data

The dataset covers activity recorded in 2015. The results describe the historical observation period and should not be assumed to represent current e-commerce behavior.

### Anonymous Visitor IDs

Visitor IDs may not represent distinct individuals across devices or sessions.

### Event-Level Data

Event counts are not interchangeable with unique visitors, unique orders, product quantities, or revenue.

### Conversion Measurement

Event ratios are descriptive measures. Accurate conversion analysis requires clearly defined visitor-level or session-level journeys and consistent event-sequencing rules.

### Retention Measurement

The retention analysis measures subsequent visitor activity, not necessarily repeat purchases.

### Incomplete Observation Windows

The beginning and end of the observation period may contain partial days or months. This could affect daily and monthly comparisons.

### Limited Financial Information

Without reliable product prices, quantities, costs, and other financial fields, the analysis cannot establish revenue or profit.

### Causal Interpretation

The analysis identifies patterns and associations. It does not establish why particular customer behaviors or order trends occurred.

---

## 17. Final Conclusion

This project demonstrates how Python, pandas, and Matplotlib can be used to analyze e-commerce behavioral data and investigate customer engagement, retention, product performance, transaction records, and order trends.

The analysis identified substantial differences between browsing activity and purchasing activity, a relatively small repeat-visitor segment, variation in product engagement, and fluctuations in daily and monthly order counts.

The results provide a foundation for further analysis of customer journeys, retention, product performance, and order behavior.

The findings should be interpreted in the context of the dataset's historical period, event-level structure, and potential observation-window limitations.

Overall, this project demonstrates practical skills in data manipulation, exploratory data analysis, metric calculation, visualization, and business-oriented interpretation.

---

## 18. Project Skills Demonstrated

* Data inspection and exploratory data analysis.
* Data manipulation using pandas.
* Filtering and grouping event-level records.
* Unique visitor and unique order calculations.
* Customer behavior analysis.
* Cohort retention analysis.
* Purchase funnel analysis.
* Product performance analysis.
* Daily and monthly time-series analysis.
* Rolling-window calculations.
* Data visualization using Matplotlib.
* Business insight development.
* Analytical limitations and metric interpretation.

---

**Project status:** Exploratory data analysis and documentation completed for the analyses described above.

**Next potential step:** Validate data coverage, review the analysis code for reproducibility, and prepare the project for publication on GitHub.
