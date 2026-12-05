# Olist Customer Retention Analysis

End-to-end customer retention analysis of the Olist Brazilian e-commerce dataset using Python (Pandas), RFM segmentation and a two-page Power BI dashboard.

## Business Problem

Olist is a Brazilian online marketplace. Most customers buy once and never return. This project answers three questions:

1. How many customers actually come back?
2. Which customer groups bring the most revenue?
3. Does late delivery explain why customers do not return?

## Dataset

- Source: [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- About 100,000 orders placed between September 2016 and October 2018
- Files used: customers, orders, order payments and order reviews
- Only delivered orders were used: 96,478 orders and 93,358 unique customers
- Raw CSV files are not included because of their size. Download them from the Kaggle link above.


```
## Approach

1. **Data preparation (Python, Pandas):** loaded the files, kept zip codes as text, filtered to delivered orders and merged customers, orders, payments and reviews.
2. **Customer identity:** `customer_id` changes with every order, so the real customer is `customer_unique_id`. All retention numbers use this column.
3. **RFM analysis:** calculated Recency (days since last purchase), Frequency (number of orders) and Monetary (total spend) for every customer.
4. **Segmentation:** grouped customers into six segments.
5. **Delivery analysis:** compared review scores and comeback rates for late and on-time first orders.
6. **Dashboard (Power BI):** built a data model with DAX measures and two report pages.

## Key Findings

- **Total revenue:** about R$ 15.42 million from delivered orders.
- **Retention is very low:** only about 3% of customers ordered more than once (2,801 of 93,358).
- **A few customers matter most:** the two High Value segments are about 23% of customers but bring about 54.6% of revenue.
- **Win-back opportunity:** the High Value - Lost segment has about 10,660 customers and about R$ 4.18 million in past revenue.
- **Late delivery hurts reviews:** about 6.8% of orders arrived late, with an average review of 2.27 against 4.29 for on-time orders.
- **Late delivery is not the main reason for low retention:** 3.04% of customers with an on-time first order came back, against 2.47% with a late first order.
```


```
## Customer Segments

| Segment | Customers | Revenue share |
|---|---|---|
| High Value - Recent | 10,907 | 27.5% |
| High Value - Lost | 10,662 | 27.1% |
| One-time - Recent | 34,391 | 19.9% |
| One-time - Lost | 34,597 | 19.8% |
| Repeat - Active | 1,549 | 3.2% |
| Repeat - At Risk | 1,252 | 2.4% |

"Lost" means the last purchase is older than for most customers (roughly seven months or more). It does not prove the customer has left for good, so "inactive" is a fair description.

## Recommendations

1. **High Value - Recent customers:** send a follow-up offer or product recommendations soon, while the first purchase is still fresh.
2. **High Value - Lost customers:** run a win-back campaign, tested on a small group first.
3. **One-time customers:** use low-cost automated emails instead of expensive campaigns.
4. **Delivery:** keep improving on-time delivery to protect review scores, but do not expect it alone to fix retention.

## Dashboard

### Page 1: Executive Summary

![Executive Summary](dashboard-page1-executive-summary.png)

### Page 2: Delivery Performance

![Delivery Performance](dashboard-page2-delivery-performance.png)
```


```
## Files in this Repository

- `olist-retention-analysis.ipynb`: the full Python analysis
- `Olist Retention Dashboard.pbix`: the Power BI dashboard
- `dashboard-page1-executive-summary.png` and `dashboard-page2-delivery-performance.png`: dashboard screenshots

## Limitations

- The data ends around October 2018, so the last months of the revenue trend are incomplete and the drop at the end is not a real decline.
- The analysis shows association, not proof of cause. Late delivery is linked to lower reviews, but this project does not prove it is the reason customers leave.
- Customers who ordered only recently had less time to come back, which can lower their comeback rate.

## Tools

Python, Pandas, Jupyter Notebook, Power BI, DAX

## Next Steps

- Add a churn prediction model using machine learning
- Analyse product categories and sellers
- Add a third dashboard page for product and region performance
```

