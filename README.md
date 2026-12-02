# Customer Analytics & RFM Segmentation for an Online Retail Store

End-to-end analysis of one year of transactions from a UK-based online retailer:
cleaning messy transactional data, finding what drives revenue, measuring customer
retention, and segmenting customers by value.


##  Key Findings

| Metric | Value |
|---|---|
| Net revenue (identified customers) | **£8.30M** |
| Customers | **4,370** across 37 countries |
| Return rate | **3.8%** of gross sales |
| Top 26% of customers (Champions) | **69% of revenue** |
| Month-1 retention of new customers | **~20%** |

1. **Growth comes from more customers, not bigger orders.** Monthly revenue roughly doubled
   (+103%) while active customers rose 88%. Orders per customer (+1%) and average order
   value (+7%) barely changed.
2. **Retention carries the business.** Returning customers grew from 44% to 81% of monthly
   active customers, while new customer acquisition fell from 416 (Jan) to 169 (Aug).
3. **Most first-time buyers don't come back quickly.** Only ~20% of new customers buy again
   the following month.
4. **Revenue is highly concentrated.** Champions (26% of customers) generate 69% of net
   revenue; 663 "At Risk" customers represent £748k of past revenue.
5. **International customers spend more.** The UK has 90% of customers but 82% of revenue.
   Customers in Norway (£3,516), Switzerland (£2,654) and Germany (£2,334) spend more each
   than UK customers (£1,714).
6. **Strong seasonality.** September–November produced ~38% of the year's revenue.

## Recommendations

1. **Protect Champions:** loyalty rewards and early access.
2. **Win back At Risk customers** with targeted reactivation campaigns.
3. **Run a second-purchase campaign** to lift month-1 retention above 20%.
4. **Strengthen acquisition outside Q4**, when new customer numbers drop.
5. **Test small campaigns in high-value international markets.**
6. **Investigate higher return rates** in Spain (11%) and Portugal (13%).

> These are hypotheses to test: the data shows patterns, not causes.

##  Dataset

Based on the [UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail):
transactions from a UK-based online retailer between 01/12/2010 and 09/12/2011.

This project uses a simplified version with five columns:

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| InvoiceNo | Invoice number ('C' prefix = cancellation) |
| AmountSpent | Line amount (negative = return) |
| InvoiceDate | Transaction date and time |
| Country | Customer's country |

The dataset is not included in this repo because of its size. Download it and save it as
`transaction_dataset.csv` in the project folder.

##  Limitations

- Covers identified customers only; guest transactions (~25% of rows) are excluded
- Only ~12 months of data, so growth and seasonality can't be fully separated
- No product or quantity columns, so product-level analysis isn't possible
- Small samples for most non-UK countries

##  Future Work

- Customer lifetime value (CLV) prediction
- Churn prediction model for At Risk customers
- K-means clustering as an alternative to rule-based RFM segments
- Interactive dashboard (Streamlit / Power BI)
