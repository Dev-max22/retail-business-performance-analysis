# Retail Sales Analysis

## Project Overview

An analysis of one year (2025) of sales transactions using Python. The data was inspected, cleaned, analysed and visualised to support business decisions.

## Business Problem

The company has raw sales records with quality problems and needs to know what drives its revenue and profit: which products, months, cities, customers, channels and discounts matter most.

## Project Objectives

- Clean the data so that sales and profit figures are reliable.
- Measure overall performance and monthly trends.
- Compare products, categories, cities, customers, channels and payment methods.
- Understand how discounts relate to profit margin.
- Recommend actions backed by the figures.

## Dataset Description

The raw file has 1,212 rows and 15 columns. The cleaned file has 1,192 rows and 18 columns.

| Column                                             | Meaning                               |
| -------------------------------------------------- | ------------------------------------- |
| transaction_id                                     | Transaction reference                 |
| transaction_date                                   | Date of sale                          |
| customer_id                                        | Customer reference                    |
| city                                               | City of the sale                      |
| sales_channel                                      | Online, Phone Order or Physical Store |
| product_name, product_category                     | Item sold and its group               |
| quantity                                           | Units bought                          |
| unit_price_ngn, unit_cost_ngn                      | Price and cost per unit (₦)           |
| discount_pct                                       | Discount as a fraction (0.05 = 5%)    |
| payment_method                                     | How the customer paid                 |
| sales_amount_ngn                                   | Revenue after discount                |
| total_cost_ngn                                     | Total cost of the units               |
| profit_ngn                                         | Sales amount minus total cost         |
| transaction_month, transaction_year, profit_margin | Added during cleaning                 |

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook.

## Data Cleaning

- Filled missing city, customer ID and payment method with "Unknown".
- Recovered 8 missing discounts from sales amount, unit price and quantity.
- Removed 9 duplicate records.
- Standardised spellings (for example "lagos", "ABUJA", "Electronic", "bank transfer").
- Converted transaction dates to datetime.
- Converted negative unit prices to positive values.
- Removed rows with zero quantity or a discount above 100%.
- Recalculated sales amount as `unit_price × quantity × (1 − discount)`, then recalculated profit.
- Added transaction month, transaction year and profit margin.

## Exploratory Data Analysis

Overall performance, sales trends, products, geography, customers, sales channels, payment methods and discounts.

## Key Findings

| Measure                   | Result      |
| ------------------------- | ----------- |
| Total revenue             | ₦64,603,320 |
| Total profit              | ₦20,740,520 |
| Profit margin             | 32.1%       |
| Transactions              | 1,192       |
| Identified customers      | 257         |
| Average transaction value | ₦54,197     |

- **Months:** December had the highest revenue (₦7.40m) and February the lowest (₦3.58m).
- **Products:** Study Desk had the highest revenue (₦16.53m), Office Chair the highest profit (₦4.58m) and Wireless Mouse the most units (252).
- **Categories:** Furniture brought in 49.5% of revenue but had the lowest category margin (28.4%).
- **Cities:** Abeokuta led in revenue (₦9.73m), profit (₦3.06m) and transactions (180).
- **Customers:** 246 of 257 identified customers (95.7%) bought more than once. CUST0294 spent the most and CUST0260 bought most often.
- **Channels:** Revenue was almost evenly split. Phone Order was slightly ahead (₦21.77m).
- **Payments:** USSD was used most (23.0% of transactions).
- **Discounts:** Average margin fell from 43.6% with no discount to 29.3% at 20% discount.

## Visualizations

### Monthly revenue trend

![Monthly revenue trend](images/monthly_revenue_trend.png)

### Monthly profit trend

![Monthly profit trend](images/monthly_profit_trend.png)

### Revenue by product

![Revenue by product](images/revenue_by_product.png)

### Profit by category

![Profit by category](images/profit_by_product_category.png)

### Revenue by city

![Revenue by city](images/revenue_by_city.png)

### Revenue by sales channel

![Revenue by sales channel](images/revenue_by_sales_channel.png)

### Payment methods

![Payment methods](images/payment_method_distribution.png)

### Transaction values

![Transaction values](images/transaction_values_distribution.png)

### Discount and profit

![Discount and profit](images/discount_profit_relationship.png)

### Top 10 customers

![Top 10 customers](images/top_10_customers.png)

## Recommendations

1. Keep Study Desk and Office Chair well stocked, and grow other categories to reduce reliance on Furniture.
2. Review Furniture supplier costs and pricing, and offer accessories alongside furniture.
3. Build up stock before March and December, and test promotions in January and February.
4. Require approval for discounts above 10%, and check whether discounts increase sales volume.
5. Test targeted promotions in Port Harcourt and Lagos.
6. Introduce a loyalty reward for repeat and high-spending customers.
7. Keep all three sales channels, and try product bundles online.
8. Keep USSD reliable and make other payment options easy to use.

## Conclusion

The business earned ₦20.74m profit on ₦64.60m revenue. Its main opportunities are improving Furniture margins, controlling discounts, planning for weaker months and keeping loyal customers. Better data capture at the point of sale would remove the "Unknown" values.

## **Author: Adeyemi Moses Abiodun(Engr_max)**
