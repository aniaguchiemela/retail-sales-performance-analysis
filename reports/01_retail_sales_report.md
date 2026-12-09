# Retail Sales Performance Analysis (2023)

**Project:** Roar Nigeria Hub, Nsukka, Data Analytics Track (TECH4YOUTH)
**Author:** Chiemela Aniagu
**Date:** 12/9/26

## 1. Problem Statement

Retailers need to know which product categories bring in the most revenue and which sell the most units. These two measures do not always point to the same category. This project asks which category leads on revenue and on quantity, whether the two rankings agree, and what the monthly pattern shows.

## 2. Objectives

1. Compare total revenue and total quantity sold across the three product categories.
2. Explain any difference between the revenue ranking and the quantity ranking using average price per unit.
3. Describe monthly revenue and monthly transaction patterns across 2023.
4. Recommend actions that the data supports, and state what it cannot show.

## 3. Data

The dataset is a retail sales file of 1,000 transactions with nine columns, including Transaction ID: Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, and Total Amount. The raw file contains transactions dated from 1 January 2023 to 1 January 2024. Two transactions fall on 1 January 2024. They were set aside so the analysis covers the twelve months of 2023, leaving 998 transactions.

The file does not state a currency, so revenue is reported as "Total Amount." The source and licence of the file should be confirmed before the raw data is shared publicly. The category mix is close to even and the records are clean, so the file should be checked against its original source before the findings are applied to a real retailer.

## 4. Method

The analysis was carried out in Python (pandas, Matplotlib) in a Jupyter notebook.

**Checks.** The file was checked for missing values and duplicate rows and Transaction IDs. None were found. Total Amount was checked against Quantity × Price per Unit on every row, with zero mismatches. The two 2024 rows were filtered out, and the filtered file was saved to `data/processed/`.

**Measures.** For each category the analysis calculates transactions, total revenue, total quantity, revenue share, quantity share, and average price per unit (revenue divided by quantity). Monthly revenue and monthly transactions by category are also calculated.

## 5. Findings

**Revenue and quantity by category.** Electronics earns the most revenue: 156,875, or 34.5% of the total. Clothing is close behind at 155,580 (34.2%), and Beauty earns 142,015 (31.2%). Clothing sells the most units, at 894 (35.6% of the total), ahead of Electronics at 848 (33.8%) and Beauty at 768 (30.6%). The revenue gap between Electronics and Clothing is 1,295, or 0.3 percentage points of total revenue, which is small. The category that sells the most units is not the category that earns the most revenue (Figure: `category_revenue_vs_quantity.png`).

**Price per unit.** Electronics and Beauty have nearly the same average price per unit (184.99 and 184.92). Clothing averages 174.03 per unit. Clothing's higher volume does not translate into the top revenue because each unit earns less. The average across all categories is 181.06 (Figure: `avg_price_per_unit_by_category.png`).

**Monthly revenue.** Revenue is highest in 2023-05 53,150  and lowest in 2023-09 23,620 (Figure: `monthly_revenue_2023.png`). Transaction counts show a similar pattern at the extremes: May has the most transactions (105) and September the fewest (65).

**Monthly transactions by category.** No category leads in every month. Clothing is the highest category from February to April, with 33, 38, and 36 transactions, and again in June. Electronics has the widest range, from 14 transactions in March to 40 in May and December. Beauty is the most consistent, staying between 20 and 31 transactions in every month (Figure: `monthly_transactions_by_category_2023.png`).

## 6. Limitations

- **One year of data.** Twelve months cannot show whether a pattern repeats each year, so the monthly findings describe 2023 only.
- **Small monthly counts.** Each category has 20 to 40 transactions per month, so one month can change a category's ranking.
- **No cost or profit data.** The file shows revenue, not margin, so the analysis cannot say which category is most profitable.
- **No currency or location.** Currency is not stated, and the data has no country or store information, so regional differences cannot be examined.
- **Unverified source.** The source and representativeness of the file have not been confirmed against an original retailer, so the findings describe this file only.

## 7. Recommendations

1. **Review Clothing's pricing against its volume.** Clothing sells the most units but earns the least per unit. Before any price change, check cost and margin, which this dataset does not include.
2. **Track Electronics' monthly swings before planning stock.** Electronics ranges from 14 to 40 transactions a month. Confirm the pattern over more than one year before planning around its peak months.
3. **Do not prioritise Beauty for change on this evidence.** It is the most stable category and sits close to the others on revenue. Any decision about Beauty would need cost or customer data.

## 8. References

- Source of the dataset used in this project: https://github.com/YasirAw
 an4831/week-1-retail-
 sales-excel-analysis.git
