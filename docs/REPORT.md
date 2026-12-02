# Five Years of Amazon Purchases in a Normalized MySQL Database

**DATA 201 · Database Technologies for Data Intelligence Applications — Group 3 Technical Report**

| | |
| --- | --- |
| **Team** | Kashif Ahmed Mohammed · Waqas Ahmed · Manomay Subban Narasimha · Mourya Arnepalli |
| **Instructor** | Dr. Guannan Liu, Department of Applied Data Science, San José State University |
| **Term / due date** | Fall 2026 · December 3, 2026 |
| **Repository** | <https://github.com/Manomaysubban-Narasimha/data201-group3-project> |

<!-- COLLABORATION NOTE: see docs/REPORT_GUIDE.md. Old note: (delete before export): each member edits and commits their own sections
     so the GitHub history of this file shows everyone's contributions (rubric: Appendix A). -->

## Contents

1. [Abstract](#1-abstract)
2. [Introduction](#2-introduction)
3. [Dataset & Data Processing](#3-dataset--data-processing)
4. [Schema & Normalization](#4-schema--normalization)
5. [Database Setup & Loading (MySQL)](#5-database-setup--loading-mysql)
6. [SQL Analysis & Results](#6-sql-analysis--results)
7. [Interactive App / Dashboard](#7-interactive-app--dashboard)
8. [Conclusion & Future Work](#8-conclusion--future-work)
9. [References & AI Use Acknowledgement](#9-references--ai-use-acknowledgement)
10. [Appendix](#10-appendix)

---

<!-- ▼ SLOT 01 · OWNER: Mourya · paste 01_abstract_introduction.md (from your *_PART.md) below this line ▼ -->

## 1. Abstract

This report documents a relational database and analysis built from *Open e-commerce 1.0*, a public dataset of 1.85 million Amazon.com purchases made from 2018 to early 2023 by 5,027 crowdsourced U.S. consumers, each linked to a demographic survey (Berke et al., 2024). Our goal was to turn two flat files into a normalized MySQL database and use SQL to explain how spending changed over time, which products and customer groups drive it, and where orders ship. We loaded the raw files into staging tables, cleaned them, and decomposed them into eight tables in third normal form (2.8 million rows) with primary keys, foreign keys, and CHECK constraints. The team wrote 28 analytical queries (8 basic, 20 advanced) using joins across up to five tables, subqueries, common table expressions, window functions, and views; a covering index cut a one-month summary query from 977 ms to 43 ms. A Streamlit dashboard presents eight interactive visualizations backed by live queries. Annual spending doubled from $5.5 million in 2018 to $11.1 million in 2021, with the sharpest jump in 2020 (+48.7% for January–October), driven by existing customers spending more rather than by new customers. Spending is concentrated: the top 10% of customers account for 36.2% of it, and the highest-income households spend 2.6 times as much per year as the lowest. Books and pet food lead every region, and customers who moved in 2021 ship outside their current state 3.7 times as often as others.

## 2. Introduction

**Motivation and background.** Consumer spending data has customarily been collected through government surveys, while companies increasingly collect similar data through their digital platforms (Berke et al., 2024). Purchase histories that are linked to who the buyer is — age, income, household, life events — are especially valuable for understanding demand, but they are rarely available outside the companies that own them. *Open e-commerce 1.0* was published to help close that gap: 5,027 U.S. Amazon customers shared five years of their purchase histories together with survey answers about demographics, lifestyle, and health, with informed consent (Berke et al., 2023, 2024).

**Problem definition and research gap.** The dataset is distributed for sharing, not for analysis. It arrives as two flat CSV files: every purchase row repeats the product's title and category, survey answers with several selections are packed into one comma-separated cell, the survey stores state *names* while purchases store state *codes*, and there is no geographic hierarchy for regional comparisons. Answering questions that combine time, products, demographics, and geography therefore requires a properly designed relational database first. Our project builds that database and uses it to answer domain questions with SQL.

**Project goals.**

1. Design an ER model and a relational schema normalized to 3NF, with enforced keys and constraints.
2. Build a reproducible MySQL loading pipeline (staging → cleaning → normalized tables) with validation checks.
3. Answer four groups of domain questions with 28 queries (7 per member: 2 basic, 5 advanced):
   - **Time** — How did spending evolve from 2018 to 2022, including seasonality and the 2020 pandemic shift? (Q01–Q04, Q08, Q18, Q20–Q22)
   - **Products** — Which categories drive spending, repeat purchases, and multi-unit buying? (Q05–Q07, Q15, Q17, Q23–Q25)
   - **Customers** — How do demographics and life events relate to spending, concentration, and retention? (Q09–Q12, Q16, Q18, Q19, Q27)
   - **Geography** — Where do orders ship, and how often outside the customer's home state? (Q13, Q14, Q24, Q26, Q28)
4. Demonstrate query performance tuning with an index and `EXPLAIN ANALYZE`.
5. Present the results in an interactive dashboard that queries the database live.

<!-- ▲ END SLOT 01 ▲ -->

---

<!-- ▼ SLOT 02 · OWNER: Manomay · paste 02_dataset.md (from your *_PART.md) below this line ▼ -->

*[Slot 02 — Manomay: paste `02_dataset.md` here]*

<!-- ▲ END SLOT 02 ▲ -->

---

<!-- ▼ SLOT 03 · OWNER: Waqas · paste 03_schema_normalization.md (from your *_PART.md) below this line ▼ -->

*[Slot 03 — Waqas: paste `03_schema_normalization.md` here]*

<!-- ▲ END SLOT 03 ▲ -->

---

<!-- ▼ SLOT 04 · OWNER: Kashif · paste 04_setup_loading.md (from your *_PART.md) below this line ▼ -->

*[Slot 04 — Kashif: paste `04_setup_loading.md` here]*

<!-- ▲ END SLOT 04 ▲ -->

---

<!-- ▼ SLOT 05 · OWNER: Manomay · paste 05_sql_overview.md (from your *_PART.md) below this line ▼ -->

*[Slot 05 — Manomay: paste `05_sql_overview.md` here]*

<!-- ▲ END SLOT 05 ▲ -->

---

<!-- ▼ SLOT 06 · OWNER: Mourya · paste 06_mourya_queries.md (from your *_PART.md) below this line ▼ -->

### 6.2 Mourya Arnepalli — spending over time (Q01–Q04, Q20–Q22)

#### Q01 · Annual spending and spend per active customer — *Basic*

**Question.** How much did customers spend each year, and how much does an active customer spend per month?
**How it works.** A single pass over `purchase_line` grouped by year. `COUNT(DISTINCT MONTH(order_date))` counts the months present, so the ten-month 2022 total can be compared fairly with full years.

```sql
SELECT YEAR(order_date)                      AS order_year,
       COUNT(DISTINCT MONTH(order_date))     AS months_in_data,
       COUNT(*)                              AS purchase_lines,
       ROUND(SUM(unit_price * quantity), 2)  AS spend_usd,
       COUNT(DISTINCT response_id)           AS active_customers,
       ROUND(SUM(unit_price * quantity) / COUNT(DISTINCT response_id)
             / COUNT(DISTINCT MONTH(order_date)), 2) AS monthly_spend_per_active_customer
FROM purchase_line
WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
GROUP BY YEAR(order_date)
ORDER BY order_year;
```

| `order_year` | `months_in_data` | `purchase_lines` | `spend_usd` | `active_customers` | `monthly_spend_per_active_customer` |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 2018 | 12 | 225,244 | 5,501,009.18 | 4,276 | 107.21 |
| 2019 | 12 | 265,854 | 6,431,871.29 | 4,517 | 118.66 |
| 2020 | 12 | 409,008 | 9,333,115.38 | 4,719 | 164.81 |
| 2021 | 12 | 467,643 | 11,114,997.64 | 4,858 | 190.66 |
| 2022 | 10 | 368,366 | 8,857,444.40 | 4,817 | 183.88 |

**Insight.** Spending grew every full year, from $5.50 M (2018) to $11.11 M (2021). The number of active customers rose only 13.6% (4,276 → 4,858), while monthly spend per active customer rose 77.8% ($107.21 → $190.66). Growth came mainly from each customer buying more, not from more customers — the pattern Q22 confirms. 2022's per-customer rate ($183.88/month) held close to the 2021 level.

#### Q02 · Seasonality by calendar month — *Basic*

**Question.** In an average year, which calendar months bring the most spending?
**How it works.** Groups by month number and divides each month's total by the number of years in which it appears (November and December occur only in 2018–2021 inside the window).

```sql
SELECT MONTH(order_date)                     AS month_no,
       COUNT(DISTINCT YEAR(order_date))      AS years_in_data,   -- November and December: 2018-2021 only
       ROUND(SUM(unit_price * quantity) / COUNT(DISTINCT YEAR(order_date)), 2) AS avg_spend_per_year_usd,
       ROUND(AVG(unit_price), 2)             AS avg_unit_price
FROM purchase_line
WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
GROUP BY MONTH(order_date)
ORDER BY avg_spend_per_year_usd DESC;
```

| `month_no` | `years_in_data` | `avg_spend_per_year_usd` | `avg_unit_price` |
| ---: | ---: | ---: | ---: |
| 12 | 4 | 955,081.54 | 22.90 |
| 11 | 4 | 838,325.67 | 24.02 |
| 7 | 5 | 767,762.51 | 23.52 |
| 6 | 5 | 730,282.28 | 23.31 |
| 10 | 5 | 723,402.51 | 22.53 |
| 8 | 5 | 707,172.05 | 21.90 |
| 5 | 5 | 693,940.03 | 22.80 |
| 3 | 5 | 684,110.16 | 22.56 |
| 4 | 5 | 665,066.19 | 22.46 |
| 9 | 5 | 642,261.72 | 21.59 |
| 1 | 5 | 627,145.16 | 21.70 |
| 2 | 5 | 571,819.21 | 22.16 |

**Insight.** December ($955 K a year on average) and November ($838 K) are the strongest months — the holiday season — and November also has the highest average unit price ($24.02). July is third, a mid-year peak that the data shows but cannot explain by itself (one candidate is Amazon's summer sale event; we did not test this). February is the weakest month, partly because it is the shortest.

#### Q03 · Same-period growth with a running total — *Advanced*

**Question.** Comparing the same months (January–October) each year, how fast did spending grow?
**How it works.** A CTE totals Jan–Oct spend per year. A **self-join** of the CTE to itself (`prev.order_year = cur.order_year - 1`) gives year-over-year growth, and a **correlated subquery** computes the running total.

```sql
WITH jan_oct AS (
  SELECT YEAR(order_date) AS order_year,
         SUM(unit_price * quantity) AS spend
  FROM purchase_line
  WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
  AND MONTH(order_date) <= 10
  GROUP BY YEAR(order_date)
)
SELECT cur.order_year,
       ROUND(cur.spend, 2) AS jan_oct_spend_usd,
       ROUND(100 * (cur.spend / prev.spend - 1), 1) AS yoy_growth_pct,
       ROUND((SELECT SUM(j.spend) FROM jan_oct j
              WHERE j.order_year <= cur.order_year), 2) AS cumulative_jan_oct_spend_usd
FROM jan_oct cur
LEFT JOIN jan_oct prev ON prev.order_year = cur.order_year - 1
ORDER BY cur.order_year;
```

| `order_year` | `jan_oct_spend_usd` | `yoy_growth_pct` | `cumulative_jan_oct_spend_usd` |
| ---: | ---: | ---: | ---: |
| 2018 | 4,209,189.37 | NULL | 4,209,189.37 |
| 2019 | 4,875,764.16 | 15.8 | 9,084,953.53 |
| 2020 | 7,248,259.35 | 48.7 | 16,333,212.88 |
| 2021 | 8,874,151.77 | 22.4 | 25,207,364.65 |
| 2022 | 8,857,444.40 | -0.2 | 34,064,809.05 |

**Insight.** Growth tripled in the first pandemic year: +15.8% in 2019, then **+48.7% in 2020**, +22.4% in 2021, and flat in 2022 (−0.2%). The 2020 level shift persisted rather than reversing; spending plateaued at the higher level.

#### Q04 · Each year's peak month versus the preceding quarter — *Advanced*

**Question.** What was the peak month each year, and how far above the previous three months was it?
**How it works.** `order_year * 12 + order_month` turns months into consecutive integers, so "the previous three months" works across year boundaries. A correlated subquery averages those three months, and another picks each year's maximum month.

```sql
WITH monthly AS (
  SELECT YEAR(order_date)  AS order_year,
         MONTH(order_date) AS order_month,
         SUM(unit_price * quantity) AS spend
  FROM purchase_line
  WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
  GROUP BY YEAR(order_date), MONTH(order_date)
),
numbered AS (
  SELECT order_year, order_month, spend,
         order_year * 12 + order_month AS month_number   -- consecutive months differ by 1, even across a new year
  FROM monthly
),
peaks AS (
  SELECT m.order_year, m.order_month, m.spend,
         (SELECT AVG(b.spend) FROM numbered b
          WHERE b.month_number BETWEEN m.month_number - 3 AND m.month_number - 1) AS prior_3_month_avg
  FROM numbered m
  WHERE m.spend = (SELECT MAX(x.spend) FROM numbered x WHERE x.order_year = m.order_year)  -- the year's best month
)
SELECT order_year,
       order_month AS peak_month,
       ROUND(spend, 2) AS spend_usd,
       ROUND(prior_3_month_avg, 2) AS prior_3_month_avg_usd,
       ROUND(100 * (spend / prior_3_month_avg - 1), 1) AS pct_above_prior_3_months
FROM peaks
ORDER BY order_year;
```

| `order_year` | `peak_month` | `spend_usd` | `prior_3_month_avg_usd` | `pct_above_prior_3_months` |
| ---: | ---: | ---: | ---: | ---: |
| 2018 | 12 | 697,228.62 | 472,842.29 | 47.5 |
| 2019 | 12 | 874,459.92 | 562,182.06 | 55.5 |
| 2020 | 12 | 1,108,722.54 | 869,876.00 | 27.5 |
| 2021 | 12 | 1,139,915.07 | 907,779.04 | 25.6 |
| 2022 | 7 | 1,108,915.68 | 875,536.05 | 26.7 |

**Insight.** December was the peak in every full year. The holiday lift over the preceding quarter shrank from +55.5% (2019) to +27.5% (2020) and +25.6% (2021), because the baseline months grew so much after 2019. In 2022, whose data ends in October, the peak was July at 26.7% above April–June.

#### Q20 · Month-over-month change in spending — *Advanced*

**Question.** How did monthly spending change from the immediately preceding month during the four complete calendar years 2018–2021?
**How it works.** A CTE builds monthly totals. `LAG()` over the months, ordered by year and month, fetches the previous month's spend and month number. The CASE expressions report a change only when the previous row really is the previous calendar month (`previous_month_number = month_number - 1`), so a gap in the data could never produce a false comparison.

```sql
WITH monthly_sales AS (
    SELECT YEAR(order_date) AS order_year,
           MONTH(order_date) AS order_month,
           COUNT(DISTINCT response_id) AS active_customers,
           SUM(unit_price * quantity) AS spend_usd
    FROM purchase_line
    WHERE order_date BETWEEN '2018-01-01' AND '2021-12-31'
    GROUP BY YEAR(order_date), MONTH(order_date)
),
monthly_comparison AS (
    SELECT order_year,
           order_month,
           order_year * 12 + order_month AS month_number,
           active_customers,
           spend_usd,
           LAG(order_year * 12 + order_month) OVER (
               ORDER BY order_year, order_month
           ) AS previous_month_number,
           LAG(spend_usd) OVER (
               ORDER BY order_year, order_month
           ) AS previous_month_spend
    FROM monthly_sales
)
SELECT order_year,
       order_month,
       active_customers,
       ROUND(spend_usd, 2) AS monthly_spend_usd,
       CASE
           WHEN previous_month_number = month_number - 1
               THEN ROUND(previous_month_spend, 2)
           ELSE NULL
       END AS prior_month_spend_usd,
       CASE
           WHEN previous_month_number = month_number - 1
                AND previous_month_spend IS NOT NULL
                AND previous_month_spend <> 0
               THEN ROUND(100.0 * (spend_usd - previous_month_spend)
                          / previous_month_spend, 1)
           ELSE NULL
       END AS month_over_month_change_pct
FROM monthly_comparison
ORDER BY order_year, order_month;
```

| `order_year` | `order_month` | `active_customers` | `monthly_spend_usd` | `prior_month_spend_usd` | `month_over_month_change_pct` |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 2018 | 1 | 2,630 | 430,849.02 | NULL | NULL |
| 2018 | 2 | 2,457 | 380,464.81 | 430,849.02 | -11.7 |
| 2018 | 3 | 2,527 | 410,311.37 | 380,464.81 | 7.8 |
| 2018 | 4 | 2,470 | 376,486.13 | 410,311.37 | -8.2 |
| 2018 | 5 | 2,539 | 412,536.56 | 376,486.13 | 9.6 |
| 2018 | 6 | 2,571 | 402,416.64 | 412,536.56 | -2.5 |

*First 6 of 48 rows shown; the full result is in [Appendix B](#appendix-b-full-results-for-long-queries).*

**Insight.** Monthly spend rose from $430,849 (January 2018) to $1,139,915 (December 2021). The largest increases are holiday ramps (November 2018 +42.6%, November 2019 +30.9%, November 2021 +30.6%) plus March 2021 (+41.1%). The largest drops are the January hangovers that follow them (−35.4% in 2019, −35.9% in 2020, −22.7% in 2021). The 2020 shift is clearly visible: after February 2020, spending rose for three straight months (+17.8%, +17.8%, +12.2%) and never fell below $724,711 for the rest of the year, whereas nine of the twelve 2019 months were below $525,000.

#### Q21 · Months with the most repeat-day shoppers — *Advanced (view)*

**Question.** Which months had the highest proportion of customers who shopped on at least two different days within that month?
**How it works.** The view `vw_mourya_customer_month_activity` stores one row per customer per month with the number of distinct shopping days. The query counts active and repeat-day customers per month, compares each month's rate with the study-wide average through a **scalar subquery**, and ranks months within each year with `DENSE_RANK()`.

```sql
CREATE OR REPLACE VIEW vw_mourya_customer_month_activity AS
SELECT YEAR(order_date) AS order_year,
       MONTH(order_date) AS order_month,
       response_id,
       COUNT(DISTINCT order_date) AS shopping_days
FROM purchase_line
WHERE order_date BETWEEN '2018-01-01' AND '2021-12-31'
GROUP BY YEAR(order_date), MONTH(order_date), response_id;

WITH monthly_repeat AS (
    SELECT order_year,
           order_month,
           COUNT(*) AS active_customers,
           SUM(CASE WHEN shopping_days >= 2 THEN 1 ELSE 0 END)
               AS repeat_day_customers
    FROM vw_mourya_customer_month_activity
    GROUP BY order_year, order_month
),
monthly_rates AS (
    SELECT order_year,
           order_month,
           active_customers,
           repeat_day_customers,
           100.0 * repeat_day_customers / active_customers AS repeat_day_pct
    FROM monthly_repeat
)
SELECT order_year,
       order_month,
       active_customers,
       repeat_day_customers,
       ROUND(repeat_day_pct, 1) AS repeat_day_customers_pct,
       CASE
           WHEN repeat_day_pct > (
               SELECT AVG(repeat_day_pct) FROM monthly_rates
           ) THEN 'Above typical month'
           ELSE 'At or below typical month'
       END AS comparison_to_study_monthly_average,
       DENSE_RANK() OVER (
           PARTITION BY order_year
           ORDER BY repeat_day_pct DESC
       ) AS rank_within_year
FROM monthly_rates
ORDER BY order_year, rank_within_year, order_month;
```

| `order_year` | `order_month` | `active_customers` | `repeat_day_customers` | `repeat_day_customers_pct` | `comparison_to_study_monthly_average` | `rank_within_year` |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 2018 | 12 | 3,232 | 2,388 | 73.9 | Above typical month | 1 |
| 2018 | 7 | 2,619 | 1,849 | 70.6 | At or below typical month | 2 |
| 2019 | 12 | 3,439 | 2,660 | 77.3 | Above typical month | 1 |
| 2019 | 11 | 3,045 | 2,210 | 72.6 | At or below typical month | 2 |
| 2020 | 12 | 3,819 | 3,075 | 80.5 | Above typical month | 1 |
| 2020 | 11 | 3,560 | 2,779 | 78.1 | Above typical month | 2 |
| 2021 | 12 | 3,928 | 3,176 | 80.9 | Above typical month | 1 |
| 2021 | 1 | 3,642 | 2,877 | 79.0 | Above typical month | 2 |

*8 of 48 rows shown (`rank_within_year <= 2`); the full result is in [Appendix B](#appendix-b-full-results-for-long-queries).*

**Insight.** December has the highest repeat-day share in every year (73.9% → 77.3% → 80.5% → 80.9%). Repeat shopping also rose steadily: monthly rates ranged from 66–74% in 2018 to 76–81% in 2021. Only one month in each of 2018 and 2019 beat the study-wide average of about 73%, compared with 9 months in 2020 and all 12 in 2021. Customers did not just spend more per order; they came back more often within the same month.

#### Q22 · How much of each month's spending came from first-time customers — *Advanced*

**Question.** What percentage of each month's spending came from customers making their first observed purchase that month?
**How it works.** A CTE finds each customer's first observed order date. It is joined back to every purchase line, and conditional `COUNT(DISTINCT CASE …)` and `SUM(CASE …)` split each month's buyers and spend into first-observed and previously observed customers.

```sql
WITH first_observed_purchase AS (
    SELECT response_id,
           MIN(order_date) AS first_order_date
    FROM purchase_line
    WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
    GROUP BY response_id
),
monthly_buyer_mix AS (
    SELECT YEAR(pl.order_date) AS order_year,
           MONTH(pl.order_date) AS order_month,
           COUNT(DISTINCT pl.response_id) AS purchasing_customers,
           COUNT(DISTINCT CASE
               WHEN YEAR(fp.first_order_date) = YEAR(pl.order_date)
                AND MONTH(fp.first_order_date) = MONTH(pl.order_date)
                   THEN pl.response_id
               ELSE NULL
           END) AS first_observed_buyers,
           SUM(CASE
               WHEN YEAR(fp.first_order_date) = YEAR(pl.order_date)
                AND MONTH(fp.first_order_date) = MONTH(pl.order_date)
                   THEN pl.unit_price * pl.quantity
               ELSE 0
           END) AS first_observed_spend,
           SUM(pl.unit_price * pl.quantity) AS total_spend
    FROM purchase_line pl
    JOIN first_observed_purchase fp
        ON fp.response_id = pl.response_id
    WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
    GROUP BY YEAR(pl.order_date), MONTH(pl.order_date)
)
SELECT order_year,
       order_month,
       purchasing_customers,
       first_observed_buyers,
       purchasing_customers - first_observed_buyers AS previously_observed_buyers,
       ROUND(first_observed_spend, 2) AS first_observed_spend_usd,
       ROUND(total_spend - first_observed_spend, 2)
           AS previously_observed_spend_usd,
       ROUND(total_spend, 2) AS total_spend_usd,
       CASE
           WHEN total_spend = 0 THEN NULL
           ELSE ROUND(100.0 * first_observed_spend / total_spend, 1)
       END AS first_observed_share_of_spend_pct
FROM monthly_buyer_mix
ORDER BY order_year, order_month;
```

| `order_year` | `order_month` | `purchasing_customers` | `first_observed_buyers` | `previously_observed_buyers` | `first_observed_spend_usd` | `previously_observed_spend_usd` | `total_spend_usd` | `first_observed_share_of_spend_pct` |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2018 | 1 | 2,630 | 2,630 | 0 | 430,849.02 | 0.00 | 430,849.02 | 100.0 |
| 2018 | 2 | 2,457 | 448 | 2,009 | 38,958.24 | 341,506.57 | 380,464.81 | 10.2 |
| 2018 | 3 | 2,527 | 268 | 2,259 | 22,863.23 | 387,448.14 | 410,311.37 | 5.6 |
| 2018 | 4 | 2,470 | 162 | 2,308 | 10,815.04 | 365,671.09 | 376,486.13 | 2.9 |
| 2018 | 5 | 2,539 | 142 | 2,397 | 9,646.34 | 402,890.22 | 412,536.56 | 2.3 |
| 2018 | 6 | 2,571 | 119 | 2,452 | 8,498.85 | 393,917.79 | 402,416.64 | 2.1 |
| 2018 | 7 | 2,619 | 95 | 2,524 | 10,417.36 | 504,257.15 | 514,674.51 | 2.0 |
| 2018 | 8 | 2,671 | 111 | 2,560 | 9,683.98 | 447,830.67 | 457,514.65 | 2.1 |
| 2018 | 9 | 2,641 | 60 | 2,581 | 7,573.66 | 399,501.46 | 407,075.12 | 1.9 |
| 2018 | 10 | 2,645 | 55 | 2,590 | 6,279.04 | 410,581.52 | 416,860.56 | 1.5 |
| 2018 | 11 | 2,904 | 89 | 2,815 | 7,423.29 | 587,167.90 | 594,591.19 | 1.2 |
| 2018 | 12 | 3,232 | 97 | 3,135 | 6,189.62 | 691,039.00 | 697,228.62 | 0.9 |
| 2019 | 1 | 2,892 | 36 | 2,856 | 2,692.49 | 447,467.61 | 450,160.10 | 0.6 |

*First 13 of 58 rows shown; the full result is in [Appendix B](#appendix-b-full-results-for-long-queries).*

**Insight.** January 2018 is 100% "first observed" by construction, because it is the first month of the data. After that, the share falls quickly: 10.2% in February 2018, below 1% from December 2018, and at most 0.6% in any month from 2020 on. The first-observed buyers add up to 5,011 — exactly the number of customers in the study window — and the 2018 total (4,276) equals Q01's 2018 active customers, a useful consistency check. Since almost no new participants appear after 2018, the growth seen in Q01, Q20, and Q21 comes almost entirely from **existing** customers. This also points to a limitation: "first observed" is not "first ever", because the histories are left-censored at January 2018.

<!-- ▲ END SLOT 06 ▲ -->

---

<!-- ▼ SLOT 07 · OWNER: Waqas · paste 07_waqas_queries.md (from your *_PART.md) below this line ▼ -->

*[Slot 07 — Waqas: paste `07_waqas_queries.md` here]*

<!-- ▲ END SLOT 07 ▲ -->

---

<!-- ▼ SLOT 08 · OWNER: Manomay · paste 08_manomay_queries.md (from your *_PART.md) below this line ▼ -->

*[Slot 08 — Manomay: paste `08_manomay_queries.md` here]*

<!-- ▲ END SLOT 08 ▲ -->

---

<!-- ▼ SLOT 09 · OWNER: Kashif · paste 09_kashif_queries.md (from your *_PART.md) below this line ▼ -->

*[Slot 09 — Kashif: paste `09_kashif_queries.md` here]*

<!-- ▲ END SLOT 09 ▲ -->

---

<!-- ▼ SLOT 10 · OWNER: Mourya · paste 10_indexing.md (from your *_PART.md) below this line ▼ -->

### 6.6 Indexing and query performance (team: `SqlScripts/indexes.sql`)

**Target query.** A one-month summary (purchase lines, customers, and spend for October 2022) — the kind of date-range aggregate the dashboard and many of our analyses run.

```sql
SELECT COUNT(*) AS purchase_lines,
       COUNT(DISTINCT response_id) AS customers,
       ROUND(SUM(unit_price * quantity), 2) AS spend_usd
FROM purchase_line
WHERE order_date >= '2022-10-01'
  AND order_date < '2022-11-01';
```

**Index.** A composite **covering** index whose leading column matches the range filter and whose remaining columns supply everything the query reads:

```sql
CREATE INDEX idx_pl_order_date_cover_spend
    ON purchase_line (order_date, response_id, unit_price, quantity);
```

**Evidence.** `indexes.sql` records `EXPLAIN` and `EXPLAIN ANALYZE` before and after creating the index, and then compares both access paths on the same live database with `IGNORE INDEX` / `FORCE INDEX`. Our run of that comparison:

| | Without index (`IGNORE INDEX`) | With covering index (`FORCE INDEX`) |
| --- | --- | --- |
| `EXPLAIN` access type | `ALL` (full table scan) | `range` on `idx_pl_order_date_cover_spend` |
| Rows examined (optimizer estimate) | 1,842,086 (11.1% filtered) | 72,494 (100% filtered) |
| `Extra` | `Using where` | `Using where; Using index` (no table lookups) |
| `EXPLAIN ANALYZE` actual time | **977 ms** (table scan of 1.85 M rows) | **42.9 ms** (index range scan of 38,328 rows) |
| Wall-clock time, three runs | 0.75 / 0.75 / 0.73 s | 0.04 / 0.04 / 0.04 s |
| Result | 38,328 lines · 3,726 customers · $935,793.58 | identical |

The `EXPLAIN ANALYZE` plan with the index:

```text
-> Aggregate: sum((purchase_line.unit_price * purchase_line.quantity)), count(0), count(distinct purchase_line.response_id)  (actual time=42.9..42.9 rows=1 loops=1)
    -> Filter: ((purchase_line.order_date >= DATE'2022-10-01') and (purchase_line.order_date < DATE'2022-11-01'))  (actual time=0.752..24.9 rows=38328 loops=1)
        -> Covering index range scan on purchase_line using idx_pl_order_date_cover_spend over ('2022-10-01' <= order_date < '2022-11-01')  (actual time=0.75..18.6 rows=38328 loops=1)
```

**Interpretation.** The index turns a scan of 1.85 million rows into a range scan of the 38 thousand rows in the month — about **23 times faster** — and because it *covers* the query, MySQL never reads the table rows. The trade-offs are extra storage and slower inserts, which suit this read-mostly analytical database. Queries that aggregate the whole five-year window benefit less, because they must read most rows anyway.

<!-- ▲ END SLOT 10 ▲ -->

---

<!-- ▼ SLOT 11 · OWNER: Manomay · paste 11_dashboard.md (from your *_PART.md) below this line ▼ -->

*[Slot 11 — Manomay: paste `11_dashboard.md` here]*

<!-- ▲ END SLOT 11 ▲ -->

---

<!-- ▼ SLOT 12 · OWNER: Kashif · paste 12_conclusion.md (from your *_PART.md) below this line ▼ -->

*[Slot 12 — Kashif: paste `12_conclusion.md` here]*

<!-- ▲ END SLOT 12 ▲ -->

---

<!-- ▼ SLOT 13 · OWNER: Waqas · paste 13_references.md (from your *_PART.md) below this line ▼ -->

*[Slot 13 — Waqas: paste `13_references.md` here]*

<!-- ▲ END SLOT 13 ▲ -->

---

<!-- ▼ SLOT 14 · OWNER: Mourya · paste 14_ai_acknowledgement.md (from your *_PART.md) below this line ▼ -->

### 9.2 AI Use Acknowledgement

The course allows generative AI for the group project as long as it is disclosed. Every member is responsible for understanding and being able to explain every line of the submitted work.

**Mourya Arnepalli — Claude Code (Anthropic, model Claude Opus 5.5), used in Visual Studio Code, November 25–29, 2026.**

- *How it was used.*
  1. **Debugging and refactoring Mourya's dashboard section** (commit `5ef1558`, `dashboard/Mourya/dashboard.py`). The AI diagnosed the dashboard, made the section independent of shared code with its own read-only query helper and per-chart error handling, replaced a deprecated Streamlit parameter, and tested the changes locally. The SQL in the section was not changed.
  2. **Drafting this report.** The AI read the course rubric in the lecture slides. It ran the team's existing SQL scripts *unchanged and read-only* against the team's local database to collect the result tables, row counts, integrity checks, and `EXPLAIN ANALYZE` output, and captured the dashboard screenshots. It also generated the relational-schema figure from `04_schema_normalized.sql` and wrote a first draft of every section, including the insights. In this session it did not write or modify any SQL query, schema, or loading script.
  3. **Splitting the report for collaborative writing.** The AI divided the draft into four equal parts (one per member) and created this report's slot template, so that each member adds and commits their own sections.
- *Verification.* Every number in Sections 5–7 comes from running the team's SQL on the loaded database, and the citations were checked against Crossref and the Harvard Dataverse API. Each member is responsible for reviewing and revising the draft write-up of their own queries.
- *Exact prompts* (verbatim, in order):
  1. "figure out and tell me what is wrong with this dashboard\app.py"
  2. "ok fix my part and the other's code should not affect my dashboard"
  3. "so right now if i run streamlit then i can see all the dashboards will appear right ?"
  4. "so basically there was an error on my code right ?"
  5. "then why was there an error, a red line error"
  6. "ok leave it"
  7. "the dashboard is running fine"
  8. "you can push the commit, but don't show that claude pushed it, just show my name there"
  9. "ok i pulled the rest of the code and all that's left is to create documentation but for that I want you to go through the lecture slides that i will placing so that you can see the rubric and generate accordingly"
  10. "I placed the slides in the lectures folder, also add them to gitignore"
  11. Answers to the AI's clarifying questions: "Full report (Recommended)" (how much to draft) and "Markdown in the repo" (format).
  12. "divide the report so that each person can equally upload content and create a template file to show where each person has to paste their part to build up github commits and contributions to this report doc"
  13. "give me the content that each person needs to upload as seprate files"
  14. "ok the dashboard images are not being visible in the report.md file, check out why"
  15. "ok rename docs folder to docs guide, and create a docs folder which i will push to github, with my part of the doc filled in"

| Member | Tool(s) used | How it was used | Exact prompts |
| --- | --- | --- | --- |
| Kashif Ahmed Mohammed | *to be completed by Kashif* | | |
| Waqas Ahmed | *to be completed by Waqas* | | |
| Manomay Subban Narasimha | *to be completed by Manomay* | | |

<!-- ▲ END SLOT 14 ▲ -->

---

<!-- ▼ SLOT 15 · OWNER: Kashif · paste 15_appendix.md (from your *_PART.md) below this line ▼ -->

*[Slot 15 — Kashif: paste `15_appendix.md` here]*

<!-- ▲ END SLOT 15 ▲ -->
