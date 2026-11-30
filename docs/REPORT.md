# Five Years of Amazon Purchases in a Normalized MySQL Database

**DATA 201 · Database Technologies for Data Intelligence Applications — Group 3 Technical Report**

| | |
| --- | --- |
| **Team** | Kashif Ahmed Mohammed · Waqas Ahmed · Manomay Subban Narasimha · Mourya Arnepalli |
| **Instructor** | Dr. Guannan Liu, Department of Applied Data Science, San José State University |
| **Term / due date** | Fall 2026 · December 3, 2026 |
| **Repository** | <https://github.com/Manomaysubban-Narasimha/data201-group3-project> |

## Contents

- [1. Abstract](#1-abstract)
- [2. Introduction](#2-introduction)
- [6. SQL Analysis & Results](#6-sql-analysis--results)
- [7. Interactive App / Dashboard](#7-interactive-app--dashboard)

---

## 1. Abstract

In this project, we used *Open e-commerce 1.0*, containing approximately 1.85 million Amazon purchase records linked to survey responses from 5,027 U.S. participants (Berke et al., 2024), in order to create and analyze a normalized MySQL database. Our main analysis covers January 2018–October 2022, while complete-year comparisons used 2018–2021. Our goal was to combine purchase histories, demographics, and geography to understand spending trends, product categories, customer differences, and shipping patterns. We loaded the purchase and survey files into staging tables, cleaned inconsistent and missing values, separated multivalued survey responses, and incorporated Census geographic reference data. The eight tables are in third normal form, containing approximately 2.8 million rows altogether, with enforced primary keys, foreign keys, and CHECK constraints. We developed 28 analytical queries, consisting of eight basic and 20 advanced queries, using joins across up to five tables, subqueries, common table expressions, window functions, and views. Additionally, the indexing experiment compares execution plans and timings for a monthly aggregation. We also have a Streamlit dashboard presenting eight interactive visualizations backed by MySQL queries. Recorded annual spending increased from $5.5 million in 2018 to $11.1 million in 2021, while January–October spending increased most sharply in 2020, by 48.7% from 2019. The highest-spending 10% of purchasing participants contributed 36.2% of spending. Annualized spending per purchasing participant was approximately 2.6 times as high in the highest household-income bracket as in the lowest. However, these findings describe the participants, should not be generalized to all Amazon shoppers, and do not establish cause and effect.

---

## 2. Introduction

**Motivation and background.** Consumer spending data has traditionally been collected through government surveys, while companies have increasingly been collecting similar data through their digital platforms (Berke et al., 2024). Having purchase histories linked to information about the buyers, such as their age, household income, and life events, allows us to obtain a better understanding about the spending patterns, as we also have information about the buyers alongside their purchases. However, public access to this type of linked data has historically been limited. In order to help address this gap, *Open e-commerce 1.0* was published, where 5,027 U.S. Amazon customers shared their purchase histories alongside survey responses about demographics, lifestyle, and health, with their informed consent (Berke et al., 2023, 2024).

**Problem definition and research gap.** Berke et al. (2024) address the limited public availability of detailed purchase histories that are linked to demographic information. Our project makes use of their dataset in order to examine spending patterns through a normalized relational database. The information present in the purchase and survey files include repeated product attributes, survey responses containing multiple selections, and states represented in different ways. In order to handle these aspects, as part of our project, we clean and integrate these files, incorporate Census geographic reference data, and organize the results into a MySQL schema. This provides a consistent structure for the data, which in turn allows us to perform the analysis of customers, products, time, and geography using SQL.

**Project goals.**

1. Design an entity–relationship (ER) model and create a relational schema normalized to third normal form (3NF), with keys and constraints being enforced by the database.
2. Build a MySQL loading pipeline that can be reproduced, where the data is first loaded into staging tables, then cleaned, and finally loaded into normalized tables. Also, include validation checks as part of this pipeline.
3. Answer four groups of domain questions with 28 queries, with each member contributing two basic queries and five advanced queries:
   - **Time** — How did spending change from January 2018 to October 2022, including seasonality and the changes that took place during 2020? (Q01–Q04, Q08, Q18, Q20–Q22)
   - **Products** — Which categories contribute the most to spending, and which categories show repeat purchasing and purchases of multiple units? (Q05–Q07, Q15, Q17, Q23–Q25)
   - **Customers** — How do demographics and life events relate to spending, concentration of spending, and customer retention? (Q09–Q12, Q16, Q18, Q19, Q27)
   - **Geography** — Where do purchases ship, and how often are these purchases shipped outside the state of residence reported by the customer in the survey? (Q13, Q14, Q24, Q26, Q28)
4. Demonstrate query performance tuning using an index and `EXPLAIN ANALYZE` in order to compare the query's execution plans and timings.
5. Present the results through an interactive Streamlit dashboard which is backed by MySQL queries.

---

## 6. SQL Analysis & Results

### 6.4 Manomay Subban Narasimha — customer spending and retention (Q09–Q12, Q17–Q19)

#### Q09 · Spending by income bracket — *Basic*

**Question.** How much is the annualized spending per purchasing customer in each income bracket, based on the purchases made from January 2018 to October 2022?
**How it works.** In order to compare the spending of customers belonging to different income brackets, I first joined the `customer` and `purchase_line` relations and grouped the purchases based on the customer's income bracket. For each particular bracket, I divided the total spending by the number of distinct purchasing customers, divided it by the 58 months in the study period, and multiplied it by 12 in order to obtain the annualized spending per customer. The entire 58 months are used for every included customer, even if they did not purchase in every month. Customers who did not purchase during this period are excluded. Finally, I used `ORDER BY CASE` so that the income brackets would be displayed in income order.

```sql
SELECT c.income_bracket,
       COUNT(DISTINCT c.response_id)              AS customers,
       ROUND(SUM(pl.unit_price * pl.quantity), 2) AS spend_usd,
       -- 58 months in the study window; x 12 turns spend per month into spend per year
       ROUND(SUM(pl.unit_price * pl.quantity) / COUNT(DISTINCT c.response_id) / 58 * 12, 2) AS spend_per_customer_per_year
FROM customer c
JOIN purchase_line pl ON pl.response_id = c.response_id
WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
GROUP BY c.income_bracket
ORDER BY CASE c.income_bracket                  -- income order, not alphabetical order
           WHEN 'Less than $25,000'   THEN 1
           WHEN '$25,000 - $49,999'   THEN 2
           WHEN '$50,000 - $74,999'   THEN 3
           WHEN '$75,000 - $99,999'   THEN 4
           WHEN '$100,000 - $149,999' THEN 5
           WHEN '$150,000 or more'    THEN 6
           ELSE 7
         END;
```

| `income_bracket` | `customers` | `spend_usd` | `spend_per_customer_per_year` |
| --- | ---: | ---: | ---: |
| Less than $25,000 | 684 | 3,486,950.54 | 1,054.73 |
| $25,000 - $49,999 | 1,184 | 7,341,421.97 | 1,282.87 |
| $50,000 - $74,999 | 1,060 | 8,123,852.68 | 1,585.66 |
| $75,000 - $99,999 | 755 | 6,776,756.20 | 1,857.07 |
| $100,000 - $149,999 | 790 | 8,990,208.52 | 2,354.48 |
| $150,000 or more | 462 | 6,147,229.02 | 2,752.90 |
| Prefer not to say | 76 | 372,018.96 | 1,012.76 |

**Insight.** The results show that annualized spending per purchasing customer increases as the income bracket increases, from approximately $1,055 for customers earning less than $25,000 to $2,753 for customers earning $150,000 or more. This means that the highest income group spends approximately 2.6 times as much per purchasing customer as the lowest income group. Additionally, the two brackets between $25,000 and $75,000 have the most customers and together contribute approximately $15.5 million in spending. This shows that both the spending per customer and the number of customers are useful to consider while comparing the income brackets.

#### Q10 · Do frequent shoppers really shop more often? — *Basic*

**Question.** Do customers who reported ordering more frequently also purchase on more days and have higher spending?
**How it works.** I joined the `customer` and `purchase_line` relations in order to group the purchase records based on the customer's self-reported order frequency. The `COUNT(DISTINCT pl.response_id, pl.order_date)` expression was used to count each unique combination of customer and purchase date. For example, if a customer purchased five different items on the same day, that day would still be counted only once for that particular customer. I divided this count by the number of distinct purchasing customers and the 58 months in the study period in order to obtain the average number of shopping days per customer per month. The annualized spending per purchasing customer is also calculated, similar to Q09.

```sql
SELECT c.order_frequency                       AS self_reported_frequency,
       COUNT(DISTINCT c.response_id)           AS customers,
       -- COUNT(DISTINCT customer, day) counts shopping days: several items on one day count once
       ROUND(COUNT(DISTINCT pl.response_id, pl.order_date) / COUNT(DISTINCT c.response_id) / 58, 2)
                                               AS actual_shopping_days_per_month,
       ROUND(SUM(pl.unit_price * pl.quantity) / COUNT(DISTINCT c.response_id) / 58 * 12, 2) AS spend_per_customer_per_year
FROM customer c
JOIN purchase_line pl ON pl.response_id = c.response_id
WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
GROUP BY c.order_frequency
ORDER BY CASE c.order_frequency
           WHEN 'Less than 5 times per month'  THEN 1
           WHEN '5 - 10 times per month'       THEN 2
           ELSE 3
         END;
```

| `self_reported_frequency` | `customers` | `actual_shopping_days_per_month` | `spend_per_customer_per_year` |
| --- | ---: | ---: | ---: |
| Less than 5 times per month | 3,225 | 1.62 | 1,030.24 |
| 5 - 10 times per month | 1,406 | 3.97 | 2,525.39 |
| More than 10 times per month | 380 | 6.72 | 4,365.48 |

**Insight.** The three groups have approximately 1.6, 4.0, and 6.7 distinct shopping days per month, respectively, alongside annualized spending of approximately $1,030, $2,525, and $4,365 per purchasing customer. This shows that customers who reported ordering more frequently also tend to purchase on more days and spend more in this dataset. However, the reported frequency and the number of distinct purchase days are different measurements. For example, several orders placed on the same day would still count as only one shopping day, so the difference between the reported frequency and these results does not necessarily mean that customers overestimated their frequency.

#### Q11 · How concentrated is spending? — *Advanced*

**Question.** How much of the total spending is contributed by the top 10% of purchasing customers, and how does this compare with the other spending groups?
**How it works.** Since the question required comparing customers based on their spending, I first created a common table expression (CTE), which is a named query result used within the same statement, to obtain the total spending of each customer. Next, I used the `RANK()` window function to rank the customers in descending order of spending. Another CTE uses `CASE` to divide the ranks into the top 10%, next 10%, next 30%, and bottom 50%. Scalar subqueries, which each return a single value, are used to obtain the customer count for the rank cutoffs. Finally, I grouped the customers based on their spending group and divided each group's spending by the overall spending obtained through another scalar subquery. Multiplying this by 100 gives the percentage contributed by each group.

```sql
WITH customer_spend AS (
    SELECT response_id,
           SUM(unit_price * quantity) AS spend
    FROM purchase_line
    WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
    GROUP BY response_id
),
ranked AS (
    SELECT spend,
           RANK() OVER (
               ORDER BY spend DESC
           ) AS spend_rank
    FROM customer_spend
),
grouped AS (
    SELECT spend,
           CASE
               WHEN spend_rank <= 0.1 * (SELECT COUNT(*) FROM customer_spend)
                   THEN '1. top 10%'
               WHEN spend_rank <= 0.2 * (SELECT COUNT(*) FROM customer_spend)
                   THEN '2. next 10%'
               WHEN spend_rank <= 0.5 * (SELECT COUNT(*) FROM customer_spend)
                   THEN '3. next 30%'
               ELSE '4. bottom 50%'
           END AS customer_group
    FROM ranked
)
SELECT customer_group,
       COUNT(*) AS customers,
       ROUND(SUM(spend), 2) AS spend_usd,
       ROUND(100 * SUM(spend) / (SELECT SUM(spend) FROM customer_spend), 1) AS share_of_spend_pct,
       ROUND(MIN(spend), 2) AS lowest_customer_usd,
       ROUND(MAX(spend), 2) AS highest_customer_usd
FROM grouped
GROUP BY customer_group
ORDER BY customer_group;
```

| `customer_group` | `customers` | `spend_usd` | `share_of_spend_pct` | `lowest_customer_usd` | `highest_customer_usd` |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1. top 10% | 501 | 14,939,270.94 | 36.2 | 19,053.33 | 107,490.92 |
| 2. next 10% | 501 | 7,848,873.46 | 19.0 | 13,008.09 | 19,053.32 |
| 3. next 30% | 1,503 | 12,679,017.93 | 30.7 | 5,373.42 | 12,970.85 |
| 4. bottom 50% | 2,506 | 5,771,275.56 | 14.0 | 4.99 | 5,373.26 |

**Insight.** The top 10% of customers consist of 501 people who each spent at least approximately $19,053 during the study period, and together they contribute 36.2% of the total spending. When the next 10% are also included, the top 20% contribute 55.2%. On the other hand, the bottom 50% contribute only 14.0% of the spending. This illustrates that a relatively small proportion of customers contribute a large proportion of the spending. Thus, it would be useful to further examine the retention of these high-spending customers. However, this query does not compare the costs and benefits of retaining customers and acquiring new customers, so it cannot establish which of these would be more valuable.

#### Q12 · Heavy buyers within each age group — *Advanced*

**Question.** Within each age group, how many purchasing customers have spent at least twice the average spending of their own age group?
**How it works.** I first created a CTE to obtain the total spending of each purchasing customer from January 2018 to October 2022, alongside their age group. Then, I created another CTE in order to obtain the number of customers, average total spending, and highest customer spending for each age group. The correlated scalar subquery uses the age group and average from the current outer row in order to count the customers whose total spending is at least twice that particular group's average. This is why the `>=` operator is used, since a customer who spent exactly twice the average should also be included. Finally, the result displays each age group's average spending, number of heavy buyers, and highest customer spending.

```sql
WITH customer_spend AS (
  SELECT c.response_id, c.age_group, SUM(pl.unit_price * pl.quantity) AS total_spend
  FROM customer c
  JOIN purchase_line pl ON pl.response_id = c.response_id
  WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
  GROUP BY c.response_id, c.age_group
),
age_group_avg AS (
  SELECT age_group,
         COUNT(*)         AS customers,
         AVG(total_spend) AS avg_spend,
         MAX(total_spend) AS top_spend
  FROM customer_spend
  GROUP BY age_group
)
SELECT a.age_group,
       a.customers,
       ROUND(a.avg_spend, 2) AS avg_total_spend_usd,
       (SELECT COUNT(*) FROM customer_spend s                  -- runs once per age group
        WHERE s.age_group = a.age_group AND s.total_spend >= 2 * a.avg_spend) AS heavy_buyers,
       ROUND(a.top_spend, 2) AS top_customer_usd
FROM age_group_avg a
ORDER BY a.age_group;
```

| `age_group` | `customers` | `avg_total_spend_usd` | `heavy_buyers` | `top_customer_usd` |
| --- | ---: | ---: | ---: | ---: |
| 18 - 24 years | 764 | 4,893.86 | 114 | 69,498.21 |
| 25 - 34 years | 1,806 | 7,352.30 | 239 | 70,636.03 |
| 35 - 44 years | 1,238 | 10,087.78 | 163 | 107,490.92 |
| 45 - 54 years | 677 | 10,234.78 | 93 | 77,858.12 |
| 55 - 64 years | 374 | 9,346.42 | 54 | 71,867.55 |
| 65 and older | 152 | 8,605.91 | 17 | 39,555.03 |

**Insight.** The average total spending is highest for the 45–54 age group at approximately $10,235, followed by the 35–44 age group at approximately $10,088. The 18–24 age group has the lowest average total spending at approximately $4,894. Across the different age groups, approximately 11.2%–14.9% of purchasing customers spend at least twice their own group's average. This shows that customers who spend much more than their group's average are present across all of the age groups, and this pattern is not restricted to just one particular age group.

#### Q17 · Top categories within each income bracket — *Advanced (view)*

**Question.** Which three product categories contribute the most spending within each income bracket, after excluding products with missing categories and gift-card categories?
**How it works.** I first created the view `vw_income_category_spend`, which is a saved query definition, by joining the `customer`, `purchase_line`, and `product` relations. This view obtains the number of distinct buyers and the spending for each combination of income bracket and category, after excluding missing categories and categories matching `%GIFT_CARD%`. Next, I used `DENSE_RANK()` in order to rank the categories separately within each income bracket. The window `SUM()` function obtains the total spending across all of the included categories in that bracket before the top three ranks are selected. This is important because each category's percentage should be calculated using all of the included category spending in that bracket, and not just the spending of the top three categories. Spending on products with missing categories and gift-card categories is excluded from this total.

```sql
CREATE OR REPLACE VIEW vw_income_category_spend AS
SELECT c.income_bracket,
       p.category,
       COUNT(DISTINCT c.response_id) AS buyers,
       SUM(pl.unit_price * pl.quantity) AS spend_usd
FROM customer c
JOIN purchase_line pl
    ON pl.response_id = c.response_id
JOIN product p
    ON p.asin = pl.asin
WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
  AND p.category IS NOT NULL
  AND p.category NOT LIKE '%GIFT_CARD%'
GROUP BY c.income_bracket, p.category;


WITH category_ranks AS (
    SELECT income_bracket,
           category,
           buyers,
           spend_usd,
           DENSE_RANK() OVER (
               PARTITION BY income_bracket
               ORDER BY spend_usd DESC
           ) AS category_rank,
           SUM(spend_usd) OVER (
               PARTITION BY income_bracket
           ) AS bracket_spend_usd
    FROM vw_income_category_spend
)
SELECT income_bracket,
       category_rank,
       category,
       buyers,
       ROUND(spend_usd, 2) AS category_spend_usd,
       CASE
           WHEN bracket_spend_usd = 0 THEN NULL
           ELSE ROUND(100 * spend_usd / bracket_spend_usd, 1)
       END AS share_of_bracket_spend_pct
FROM category_ranks
WHERE category_rank <= 3
ORDER BY CASE income_bracket
             WHEN 'Less than $25,000'   THEN 1
             WHEN '$25,000 - $49,999'   THEN 2
             WHEN '$50,000 - $74,999'   THEN 3
             WHEN '$75,000 - $99,999'   THEN 4
             WHEN '$100,000 - $149,999' THEN 5
             WHEN '$150,000 or more'    THEN 6
             ELSE 7
         END,
         category_rank,
         category;
```

| `income_bracket` | `category_rank` | `category` | `buyers` | `category_spend_usd` | `share_of_bracket_spend_pct` |
| --- | ---: | --- | ---: | ---: | ---: |
| Less than $25,000 | 1 | ABIS_BOOK | 524 | 127,122.88 | 4.0 |
| Less than $25,000 | 2 | NOTEBOOK_COMPUTER | 97 | 71,245.30 | 2.2 |
| Less than $25,000 | 3 | PET_FOOD | 245 | 62,497.72 | 2.0 |
| $25,000 - $49,999 | 1 | ABIS_BOOK | 953 | 228,637.72 | 3.4 |
| $25,000 - $49,999 | 2 | PET_FOOD | 449 | 164,258.48 | 2.5 |
| $25,000 - $49,999 | 3 | NOTEBOOK_COMPUTER | 174 | 121,029.15 | 1.8 |
| $50,000 - $74,999 | 1 | ABIS_BOOK | 889 | 256,593.97 | 3.4 |
| $50,000 - $74,999 | 2 | PET_FOOD | 382 | 122,539.12 | 1.6 |
| $50,000 - $74,999 | 3 | NOTEBOOK_COMPUTER | 136 | 112,222.24 | 1.5 |
| $75,000 - $99,999 | 1 | ABIS_BOOK | 647 | 209,846.76 | 3.4 |
| $75,000 - $99,999 | 2 | NUTRITIONAL_SUPPLEMENT | 455 | 119,588.92 | 1.9 |
| $75,000 - $99,999 | 3 | PET_FOOD | 336 | 104,729.93 | 1.7 |
| $100,000 - $149,999 | 1 | ABIS_BOOK | 706 | 245,432.87 | 3.0 |
| $100,000 - $149,999 | 2 | PET_FOOD | 364 | 155,152.69 | 1.9 |
| $100,000 - $149,999 | 3 | SHOES | 490 | 135,221.76 | 1.6 |
| $150,000 or more | 1 | ABIS_BOOK | 412 | 199,145.53 | 3.5 |
| $150,000 or more | 2 | PET_FOOD | 212 | 105,896.30 | 1.9 |
| $150,000 or more | 3 | SHOES | 316 | 89,213.02 | 1.6 |
| Prefer not to say | 1 | ABIS_BOOK | 55 | 14,662.38 | 4.3 |
| Prefer not to say | 2 | NOTEBOOK_COMPUTER | 7 | 7,397.64 | 2.2 |
| Prefer not to say | 3 | PET_FOOD | 24 | 6,518.10 | 1.9 |

**Insight.** Books are the highest-spending category in every income bracket, contributing approximately 3.0%–4.3% of each bracket's spending on products with known categories after excluding gift-card categories. Additionally, pet food is among the top three categories in every bracket. Notebook computers appear in the top three for the brackets below $75,000, alongside the group who preferred not to state their income. Shoes appear in the two income brackets of $100,000 or more. These results allow us to observe how the top categories differ across income brackets, however, the query itself does not explain why these differences exist.

#### Q18 · Year-over-year spending per customer by age group — *Advanced*

**Question.** How did the average annual spending per purchasing customer change from the previous year for each age group from 2018 to 2021?
**How it works.** In order to compare the spending across years, I first created a CTE to obtain the total spending and number of distinct purchasing customers for each age group in each year. Dividing the spending by the customer count gives the average annual spending per purchasing customer for that particular group and year. Next, I used `LAG()` with `PARTITION BY age_group` in another CTE to obtain the previous row's year and spending per customer within the same age group. The `CASE` conditions make sure that this row actually belongs to the previous calendar year before making the comparison. The percentage change is calculated only when the previous year's spending is also present and nonzero. There is no percentage change for 2018 because the query does not include an earlier year to compare it with.

```sql
WITH age_year_spend AS (
    SELECT COALESCE(c.age_group, 'Unknown') AS age_group,
           YEAR(pl.order_date) AS order_year,
           COUNT(DISTINCT c.response_id) AS purchasing_customers,
           SUM(pl.unit_price * pl.quantity) AS total_spend,
           SUM(pl.unit_price * pl.quantity) /
               COUNT(DISTINCT c.response_id) AS spend_per_customer
    FROM customer c
    JOIN purchase_line pl
        ON pl.response_id = c.response_id
    WHERE pl.order_date BETWEEN '2018-01-01' AND '2021-12-31'
    GROUP BY COALESCE(c.age_group, 'Unknown'),
             YEAR(pl.order_date)
),
spending_trends AS (
    SELECT age_group,
           order_year,
           purchasing_customers,
           total_spend,
           spend_per_customer,
           LAG(order_year) OVER (
               PARTITION BY age_group
               ORDER BY order_year
           ) AS previous_year,
           LAG(spend_per_customer) OVER (
               PARTITION BY age_group
               ORDER BY order_year
           ) AS previous_year_spend_per_customer
    FROM age_year_spend
)
SELECT age_group,
       order_year,
       purchasing_customers,
       ROUND(total_spend, 2) AS total_spend_usd,
       ROUND(spend_per_customer, 2) AS spend_per_customer_usd,
       CASE
           WHEN previous_year = order_year - 1
               THEN ROUND(previous_year_spend_per_customer, 2)
           ELSE NULL
       END AS previous_year_spend_per_customer_usd,
       CASE
           WHEN previous_year = order_year - 1
                AND previous_year_spend_per_customer IS NOT NULL
                AND previous_year_spend_per_customer <> 0
           THEN ROUND(
               100 * (spend_per_customer -
                      previous_year_spend_per_customer)
                   / previous_year_spend_per_customer, 1
           )
           ELSE NULL
       END AS yoy_spending_change_pct
FROM spending_trends
ORDER BY age_group, order_year;
```

| `age_group` | `order_year` | `purchasing_customers` | `total_spend_usd` | `spend_per_customer_usd` | `previous_year_spend_per_customer_usd` | `yoy_spending_change_pct` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 18 - 24 years | 2018 | 536 | 355,731.49 | 663.68 | NULL | NULL |
| 18 - 24 years | 2019 | 639 | 509,507.35 | 797.35 | 663.68 | 20.1 |
| 18 - 24 years | 2020 | 688 | 852,289.31 | 1,238.79 | 797.35 | 55.4 |
| 18 - 24 years | 2021 | 731 | 1,085,765.13 | 1,485.31 | 1,238.79 | 19.9 |
| 25 - 34 years | 2018 | 1,547 | 1,678,432.16 | 1,084.96 | NULL | NULL |
| 25 - 34 years | 2019 | 1,618 | 2,023,768.36 | 1,250.78 | 1,084.96 | 15.3 |
| 25 - 34 years | 2020 | 1,699 | 2,982,371.60 | 1,755.37 | 1,250.78 | 40.3 |
| 25 - 34 years | 2021 | 1,742 | 3,693,989.21 | 2,120.54 | 1,755.37 | 20.8 |
| 35 - 44 years | 2018 | 1,109 | 1,741,942.95 | 1,570.73 | NULL | NULL |
| 35 - 44 years | 2019 | 1,148 | 1,990,795.17 | 1,734.14 | 1,570.73 | 10.4 |
| 35 - 44 years | 2020 | 1,184 | 2,847,738.39 | 2,405.18 | 1,734.14 | 38.7 |
| 35 - 44 years | 2021 | 1,210 | 3,344,131.03 | 2,763.74 | 2,405.18 | 14.9 |
| 45 - 54 years | 2018 | 598 | 977,731.41 | 1,635.00 | NULL | NULL |
| 45 - 54 years | 2019 | 617 | 1,090,450.98 | 1,767.34 | 1,635.00 | 8.1 |
| 45 - 54 years | 2020 | 641 | 1,591,947.10 | 2,483.54 | 1,767.34 | 40.5 |
| 45 - 54 years | 2021 | 659 | 1,793,264.36 | 2,721.19 | 2,483.54 | 9.6 |
| 55 - 64 years | 2018 | 346 | 549,882.51 | 1,589.26 | NULL | NULL |
| 55 - 64 years | 2019 | 349 | 592,833.76 | 1,698.66 | 1,589.26 | 6.9 |
| 55 - 64 years | 2020 | 360 | 758,857.67 | 2,107.94 | 1,698.66 | 24.1 |
| 55 - 64 years | 2021 | 366 | 869,898.86 | 2,376.77 | 2,107.94 | 12.8 |
| 65 and older | 2018 | 140 | 197,288.66 | 1,409.20 | NULL | NULL |
| 65 and older | 2019 | 146 | 224,515.67 | 1,537.78 | 1,409.20 | 9.1 |
| 65 and older | 2020 | 147 | 299,911.31 | 2,040.21 | 1,537.78 | 32.7 |
| 65 and older | 2021 | 150 | 327,949.05 | 2,186.33 | 2,040.21 | 7.2 |

**Insight.** Every age group had its largest percentage increase in 2020, with the 18–24 group increasing by 55.4%, followed by the 45–54 group at 40.5% and the 25–34 group at 40.3%. The 18–24 group's average annual spending per purchasing customer increased from approximately $664 to $1,485 over the period, which is approximately 2.2 times as much, although this group still had the lowest spending per customer. By 2021, the 35–44 age group had the highest spending per customer at approximately $2,764. The age groups are based on the age reported in the survey, rather than the customer's age when each purchase was made. Also, each year's average includes the customers who purchased in that year, so the customers included can change and the change in the group average does not necessarily mean that the same individuals increased their spending by that amount.

#### Q19 · Next-year retention by age group — *Advanced*

**Question.** What percentage of each age group's purchasing customers in a particular year purchased again in the following year?
**How it works.** I first created a CTE containing the distinct customers who purchased in each year from 2018 to 2021, alongside their age group. Using `DISTINCT` makes sure that a customer who made several purchases in the same year still appears only once for that year. Next, I used a correlated `EXISTS` subquery to check whether the same customer also purchased in the following year. If a matching record exists, `returned_next_year` is set to 1, otherwise it is set to 0. The final query groups these records by base year and age group, adds the return flags, divides this by the number of base-year purchasing customers, and multiplies it by 100 in order to obtain the retention percentage. Only 2018–2020 are used as base years because 2021 is the last year available for checking returns in this query.

```sql
WITH yearly_buyers AS (
    SELECT DISTINCT
           pl.response_id,
           COALESCE(c.age_group, 'Unknown') AS age_group,
           YEAR(pl.order_date) AS order_year
    FROM purchase_line pl
    JOIN customer c
        ON c.response_id = pl.response_id
    WHERE pl.order_date BETWEEN '2018-01-01' AND '2021-12-31'
),

retention_flags AS (
    SELECT y.response_id,
           y.age_group,
           y.order_year,
           CASE
               WHEN EXISTS (
                   SELECT 1
                   FROM yearly_buyers next_year
                   WHERE next_year.response_id = y.response_id
                     AND next_year.order_year = y.order_year + 1
               ) THEN 1
               ELSE 0
           END AS returned_next_year
    FROM yearly_buyers y
    WHERE y.order_year BETWEEN 2018 AND 2020
)

SELECT order_year,
       order_year + 1 AS following_year,
       age_group,
       COUNT(*) AS purchasing_customers,
       SUM(returned_next_year) AS returning_customers,
       ROUND(100.0 * SUM(returned_next_year) / COUNT(*), 1)
           AS retention_rate_pct
FROM retention_flags
GROUP BY order_year, age_group
ORDER BY order_year, age_group;
```

| `order_year` | `following_year` | `age_group` | `purchasing_customers` | `returning_customers` | `retention_rate_pct` |
| ---: | ---: | --- | ---: | ---: | ---: |
| 2018 | 2019 | 18 - 24 years | 536 | 512 | 95.5 |
| 2018 | 2019 | 25 - 34 years | 1,547 | 1,484 | 95.9 |
| 2018 | 2019 | 35 - 44 years | 1,109 | 1,085 | 97.8 |
| 2018 | 2019 | 45 - 54 years | 598 | 579 | 96.8 |
| 2018 | 2019 | 55 - 64 years | 346 | 332 | 96.0 |
| 2018 | 2019 | 65 and older | 140 | 137 | 97.9 |
| 2019 | 2020 | 18 - 24 years | 639 | 612 | 95.8 |
| 2019 | 2020 | 25 - 34 years | 1,618 | 1,577 | 97.5 |
| 2019 | 2020 | 35 - 44 years | 1,148 | 1,118 | 97.4 |
| 2019 | 2020 | 45 - 54 years | 617 | 608 | 98.5 |
| 2019 | 2020 | 55 - 64 years | 349 | 346 | 99.1 |
| 2019 | 2020 | 65 and older | 146 | 143 | 97.9 |
| 2020 | 2021 | 18 - 24 years | 688 | 674 | 98.0 |
| 2020 | 2021 | 25 - 34 years | 1,699 | 1,662 | 97.8 |
| 2020 | 2021 | 35 - 44 years | 1,184 | 1,169 | 98.7 |
| 2020 | 2021 | 45 - 54 years | 641 | 634 | 98.9 |
| 2020 | 2021 | 55 - 64 years | 360 | 357 | 99.2 |
| 2020 | 2021 | 65 and older | 147 | 146 | 99.3 |

**Insight.** The retention percentages range from 95.5% to 99.3%, and all age groups have retention of at least 97.8% from 2020 to 2021. The 18–24 age group had the lowest retention for the 2018 base year at 95.5%. However, the participants were recruited between November 2022 and March 2023 and were required to have an active Amazon account that they had used since 2018 (Berke et al., 2024). Thus, these results describe repeat purchasing within this particular group of participants. Customers who stopped shopping earlier may be less represented due to these requirements, which is called survivorship bias, so the high percentages should be interpreted with this selection of participants in mind.

---

## 7. Interactive App / Dashboard

### 7.2 Visualizations

| # | Member | Query | Visualization | Interactivity |
| ---: | --- | --- | --- | --- |
| 1 | Manomay | Q18 | Line chart showing the annual spending per purchasing customer for each age group from 2018–2021. The metric toggle can also be used to show the percentage change from the previous year for 2019–2021 as a grouped bar chart. | Metric toggle, tooltips, and an expandable full query results table |
| 2 | Manomay | Q19 | Heatmap showing the percentage of each age group's purchasing customers in a particular base year who purchased again in the following year. The base years are 2018–2020, with returns checked in 2019–2021, respectively. | Tooltips and an expandable full query results table |

### 7.3 Screenshots

![Figure 3(a). The first visualization showing the annual spending per purchasing customer for each age group from 2018–2021 (Q18).](figures/dashboard_manomay_q18_spending.png)

*Figure 3(a). The first visualization shows the annual spending per purchasing customer for each age group from 2018–2021 (Q18). This allows the user to compare how the average spending of each age group changed across the four years.*

![Figure 3(b). The same Q18 visualization after using the metric toggle to show the percentage change from the previous year for 2019–2021.](figures/dashboard_manomay_q18_yoy.png)

*Figure 3(b). The same visualization after choosing the year-over-year change option (Q18). Here, the three bars for each age group show how much its average annual spending per purchasing customer changed from the previous year in 2019, 2020, and 2021, respectively.*

![Figure 3(c). The second visualization showing the percentage of each age group's buyers in a base year from 2018–2020 who purchased again in the following year (Q19).](figures/dashboard_manomay_q19_retention.png)

*Figure 3(c). The second visualization shows the percentage of each age group's buyers in a particular base year from 2018–2020 who purchased again in the following year (Q19). In this case, darker cells indicate higher retention within the displayed range, allowing the user to compare the percentages across age groups and base years.*

The metric toggle in Q18 can be used in order to compare either the annual spending per purchasing customer or the percentage change from the previous year. Both views use the same query results, so the user can switch between them to obtain a better understanding of the spending trends. There is no percentage change for 2018 because the query does not include an earlier year to compare it with. In the case of Q19, the base-year buyers are the customers against whom the returning customers are compared. For example, the 2018 column shows what percentage of each age group's buyers in 2018 purchased again in 2019. Similarly, the 2019 and 2020 columns refer to returns in 2020 and 2021, respectively. Also, each visualization has tooltips and an expandable full query results table, which in turn allows the user to go through the values that are part of the visualization in more detail.
