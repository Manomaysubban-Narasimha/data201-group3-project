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

## 3. Dataset & Data Processing

### 3.1 Source

*Open e-commerce 1.0: Five years of crowdsourced U.S. Amazon purchase histories with user demographics*, version 1.0, published on Harvard Dataverse under a CC0 1.0 public-domain dedication (Berke et al., 2023) and described in *Scientific Data* (Berke et al., 2024). To place each state in its U.S. Census division and region we added two U.S. Census Bureau reference files (U.S. Census Bureau, n.d., 2023).

| File | Rows | Columns | Content |
| --- | ---: | ---: | --- |
| `amazon-purchases.csv` | 1,850,717 | 8 | One row per purchased item: order date, unit price, quantity, shipping state, title, ASIN/ISBN, category, survey response ID |
| `survey.csv` | 5,027 | 23 | One row per participant: demographics, Amazon use, health and habits, data-sharing opinions, 2021 life changes |
| `state.txt` | 57 | 4 | State/territory FIPS code, USPS code, name |
| `NST-EST2023-ALLDATA.csv` | 66 | 60 (5 used) | Census summary rows for the nation, regions, divisions, and states |

The data mixes the attribute types the project requires: **time** (`order_date`), **numeric** (`unit_price`, `quantity`), and **categorical** (product category, shipping state, and 21 survey answers such as age group, income bracket, and order frequency).

### 3.2 Data quality issues and how we handled them

| Issue found in the raw files | Extent | Handling (script) |
| --- | --- | --- |
| Missing values stored as empty strings | ship state, title, ASIN, category | Converted to `NULL` (`03_datacleaning_staging.sql`, 3a) |
| Purchase rows without a product code | 973 rows | Removed — they cannot reference a product (`05`, 5e) |
| Purchase rows dated after March 2023, when collection had ended | 18 rows | Removed (`05`, 5e) |
| Quantity stored as decimals (`1.0`, `2.0`) | all rows | Loaded as `SMALLINT UNSIGNED` with `CHECK (quantity >= 1)` |
| Stray spaces in survey answers, including around list commas (`'Lost a job ,Divorce'`) | many cells | `TRIM` and `REPLACE` (3b) |
| Multi-select answers packed in one cell (race, 2021 life changes) | 5,329 and 2,055 answers | Split into one row per answer with `FIND_IN_SET`; a check confirms that no answer was lost (3c) |
| Survey stores state names; purchases store USPS codes | 5,027 respondents | Names mapped to codes through the Census `state` table; 2 respondents living outside the U.S. get `NULL` (5b) |
| Products renamed over time (one ASIN, several titles) | 3.1% of products | Keep each product's latest non-empty title and category (5d) |
| Products whose listing no longer existed at export | 62,641 without a title, 62,523 (6.7%) without a category | Kept with `NULL`; shown as `UNKNOWN` where relevant |
| Purchases with no shipping address (gift cards, digital items) | 87,127 lines (4.7%) | `ship_state_code` left `NULL` |
| Puerto Rico has no Census division or region | 1 state row | `division_id` left `NULL` |
| No order ID or line ID in the source | — | Surrogate key `line_id` = the row's position in the file |

**Study window.** Most queries use January 2018 – October 2022, the months for which every participant's history is complete. Queries that compare full calendar years (Q18–Q21) use 2018–2021.

---

## 4. Schema & Normalization

### 4.1 ER diagram

Figure 1 is the team's conceptual ER diagram (source: `ER Diagram.drawio.xml`). It has six entities — CUSTOMER, PRODUCT, PURCHASE LINE, STATE, CENSUS DIVISION, CENSUS REGION — and four relationships: a customer *lives in* a state, a purchase line *ships to* a state, a state is *in* a division, and a division is *in* a region. Customers *place* purchase lines, and each line is for one product. Race and 2021 life changes are **multivalued attributes** of CUSTOMER, and the survey answers are grouped as composite attributes (demographics, Amazon use, health & habits, data-use opinions).

![Figure 1. Conceptual ER diagram of the Amazon purchase database.](/docs/figures/er_diagram.png)

*Figure 1. Conceptual ER diagram (Chen notation).*

### 4.2 Relational schema (PK/FK)

![Figure 2. Relational schema with primary keys, foreign keys and constraints.](/docs/figures/relational_schema.png)

*Figure 2. Relational schema as implemented in `SqlScripts/04_schema_normalized.sql` (8 tables). PK = primary key, FK = foreign key, UK = unique key; a circle on a relationship end means the foreign key may be `NULL`.*

<u>Underline</u> = primary key, *italic* = foreign key:

- **census_region**(<u>region_id</u>, region_name UNIQUE)
- **census_division**(<u>division_id</u>, division_name UNIQUE, *region_id* → census_region)
- **state**(<u>state_code</u>, state_name UNIQUE, *division_id* → census_division, nullable)
- **customer**(<u>response_id</u>, age_group, hispanic_origin, education, income_bracket, gender, sexual_orientation, *state_code* → state (nullable), account_sharing, household_size, order_frequency, cigarettes, marijuana, alcohol, diabetes, wheelchair, sell_own_data, sell_consumer_data, small_biz_access, census_use, research_use)
- **customer_race**(<u>*response_id*</u> → customer, <u>race</u>)
- **customer_life_change**(<u>*response_id*</u> → customer, <u>life_change</u>)
- **product**(<u>asin</u>, title, category)
- **purchase_line**(<u>line_id</u>, *response_id* → customer, *asin* → product, order_date, unit_price, quantity, *ship_state_code* → state (nullable))

**Key constraints.** Every table has a named primary key and every relationship a named foreign key. Names are `UNIQUE`; attributes that must always exist are `NOT NULL`. `CHECK` constraints restrict enumerated survey answers to their allowed values (age group, Hispanic origin, education, income, gender, account sharing, household size, order frequency, race, life change) and enforce `unit_price > 0` and `quantity >= 1`. Identifiers use `ascii_bin` collation so that case-sensitive ASINs and response IDs compare exactly; titles use `utf8mb4`.

### 4.3 Normalization to 3NF

| Normal form | Violation in the source | Decomposition |
| --- | --- | --- |
| **1NF** — atomic values | `Q-demos-race` and `Q-life-changes` hold several answers in one cell (`'White or Caucasian,Asian'`). | `customer_race` and `customer_life_change`, one row per answer, with composite primary keys `(response_id, race)` and `(response_id, life_change)` that also block duplicate answers. |
| **2NF** — no partial dependencies | Every purchase row repeats the product's `title` and `category`, which depend only on `asin` and not on the whole purchase. Customer attributes are likewise repeated for each purchase. | `product(asin, title, category)` and `customer(response_id, …)`; `purchase_line` keeps only the facts of the purchase plus foreign keys. |
| **3NF** — no transitive dependencies | In the flattened Census data, `state → division → region` (every Pacific state repeats "Pacific, West"). The survey's state *name* also depends on the state code. | `census_region`, `census_division`, and `state` tables; customers store only `state_code`. |

In the final schema, every non-key attribute depends on the key, the whole key, and nothing but the key. We added the surrogate key `line_id` because the source has no order identifier, and two identical rows (same customer, product, date, and price) can be legitimate repeat purchases.

---

<!-- ▼ SLOT 04 · OWNER: Kashif · paste 04_setup_loading.md (from your *_PART.md) below this line ▼ -->

## 5. Database Setup & Loading (MySQL)

**Environment.** MySQL Community Server 8 (we tested on 8.0.46; the README requires 8.4 or 8.0.18+ for `EXPLAIN ANALYZE`), MySQL Workbench, and Python 3.12+ for the dashboard. The README gives full installation and run steps for Windows and macOS.

**Pipeline.** The raw files are loaded unchanged into staging tables, cleaned in SQL, and then copied into the normalized tables. Every step is a script in `SqlScripts/`, run in this order:

| Order | Script | What it does |
| ---: | --- | --- |
| 1 | `04_schema_normalized.sql` | Creates the `amazon_ecommerce` database (utf8mb4) and the 8 normalized tables with all constraints |
| 2 | `01_schema_staging.sql` | Creates 7 staging tables that mirror the raw files (all text) |
| 3 | `02_dataloading_staging.sql` | `LOAD DATA INFILE` for the four files, with explicit character sets and line endings; `@skip` discards 55 unused Census columns |
| 4 | `03_datacleaning_staging.sql` | Cleans values, splits multi-select answers (1NF), and flattens the Census hierarchy with a three-way self-join |
| 5 | `05_dataloading_normalized.sql` | `INSERT … SELECT` into the final tables, resolves product titles with CTEs, drops the 991 invalid rows, runs `ANALYZE TABLE`, and reconciles row counts and spend |
| 6 | `indexes.sql` | Index demonstration (Section 6.5) |
| 7 | `06_analytical_queries.sql` | The 28 analytical queries and their 4 views |

**Final row counts** (verified on the loaded database; they match the expected counts in the README):

| Table | Rows | | Staging table | Rows |
| --- | ---: | --- | --- | ---: |
| `census_region` | 4 | | `stg_census_codes` | 57 |
| `census_division` | 9 | | `stg_census_areas` | 66 |
| `state` | 52 | | `stg_census` (flattened) | 52 |
| `customer` | 5,027 | | `stg_survey` | 5,027 |
| `customer_race` | 5,329 | | `stg_survey_race` | 5,329 |
| `customer_life_change` | 2,055 | | `stg_survey_life_change` | 2,055 |
| `product` | 939,072 | | `stg_purchase` | 1,850,717 |
| `purchase_line` | 1,849,726 | | | |
| **Total (normalized)** | **2,801,274** | | | |

**Integrity checks.** Beyond the foreign keys, which MySQL enforces on insert, we checked the loaded data directly:

| Check | Result |
| --- | ---: |
| `purchase_line` rows whose customer, product, or shipping state does not exist | 0 / 0 / 0 |
| Duplicate `line_id` values | 0 |
| Staged rows to keep vs. loaded `purchase_line` rows (script 5 reconciliation) | 1,849,726 = 1,849,726 |
| Survey rows vs. `customer` rows | 5,027 = 5,027 |
| Raw purchase rows − 973 without ASIN − 18 out of range | 1,850,717 − 991 = 1,849,726 |
| Order-date range in `purchase_line` | 2018-01-01 to 2023-03-22 |
| Customers with at least one purchase | 5,022 |
| Purchase lines in the study window (Jan 2018 – Oct 2022) | 1,736,115 |
| Total spend loaded | $44,031,716.19 |


<!-- ▲ END SLOT 04 ▲ -->

---

## 6. SQL Analysis & Results

### 6.1 Query portfolio and coverage

The team wrote **28 queries — 8 basic and 20 advanced, seven per member** — all saved in `SqlScripts/06_analytical_queries.sql`. Every member's advanced queries span at least four of the advanced categories (subqueries, CTEs, window functions, views); the index work in Section 6.6 covers indexing and performance. Multi-table joins of three or more tables appear in Q13 (4 tables), Q17 (3 tables, through a view), and Q24, Q26, and Q28 (5 tables). The runtimes below are from one run on a laptop with MySQL 8.0.46 and the index from Section 6.6 in place.

| # | Member | Type | Techniques | Runtime (s) |
| --- | --- | --- | --- | ---: |
| Q01 | Mourya | Basic | GROUP BY, aggregates, COUNT(DISTINCT) | 5.9 |
| Q02 | Mourya | Basic | GROUP BY, ORDER BY | 2.7 |
| Q03 | Mourya | Advanced | CTE, self-join, correlated subquery (running total) | 2.2 |
| Q04 | Mourya | Advanced | CTEs, correlated subqueries | 2.5 |
| Q20 | Mourya | Advanced | CTEs, `LAG()` window function, CASE | 3.3 |
| Q21 | Mourya | Advanced | **VIEW**, CTEs, scalar subquery, `DENSE_RANK()` | 4.2 |
| Q22 | Mourya | Advanced | CTE, JOIN, conditional `COUNT(DISTINCT CASE …)` | 22.0 |
| Q05 | Waqas | Basic | JOIN, GROUP BY, COALESCE, LIMIT | 13.9 |
| Q06 | Waqas | Basic | CASE bands, GROUP BY | 3.0 |
| Q07 | Waqas | Advanced | CTEs, correlated COUNT subquery (rank without window functions) | 22.7 |
| Q08 | Waqas | Advanced | CTEs, conditional sums, scalar subqueries | 8.0 |
| Q23 | Waqas | Advanced | **VIEW**, CTE, scalar subquery, HAVING | 21.5 |
| Q24 | Waqas | Advanced | 5-table JOIN, CTEs, `DENSE_RANK()`, window `SUM()` | 23.7 |
| Q25 | Waqas | Advanced | CTEs, conditional aggregation, `DENSE_RANK()` | 27.7 |
| Q09 | Manomay | Basic | JOIN, GROUP BY, ORDER BY CASE | 17.2 |
| Q10 | Manomay | Basic | JOIN, GROUP BY, multi-column COUNT(DISTINCT) | 22.3 |
| Q11 | Manomay | Advanced | CTEs, `RANK()` window function, CASE | 10.9 |
| Q12 | Manomay | Advanced | CTEs, correlated scalar subquery | 14.9 |
| Q17 | Manomay | Advanced | **VIEW**, 3-table JOIN, CTE, `DENSE_RANK()`, window `SUM()` | 28.3 |
| Q18 | Manomay | Advanced | CTEs, JOIN, `LAG()` window function | 10.0 |
| Q19 | Manomay | Advanced | CTE, correlated `EXISTS` subquery | 7.2 |
| Q13 | Kashif | Basic | 4-table LEFT JOIN, COALESCE, CASE | 7.2 |
| Q14 | Kashif | Basic | JOIN, LEFT JOIN, CASE | 12.2 |
| Q15 | Kashif | Advanced | CTE, GROUP BY / HAVING, aggregate-then-join | 7.8 |
| Q16 | Kashif | Advanced | CTEs, CASE, correlated `EXISTS` | 15.6 |
| Q26 | Kashif | Advanced | **VIEW**, 5-table JOIN, conditional aggregation | 10.8 |
| Q27 | Kashif | Advanced | CTEs, correlated `EXISTS`, conditional aggregation | 10.0 |
| Q28 | Kashif | Advanced | 5-table JOIN, CTEs, `DENSE_RANK()` | 11.9 |

Unless stated otherwise, spend means `unit_price × quantity` in USD.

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

### 6.3 Waqas Ahmed — products and categories (Q05–Q08, Q23–Q25)

#### Q05 · Top categories by spend — *Basic*

**Question.** Which 10 product categories earn the most, and how many customers buy them?
**How it works.** Joins `purchase_line` to `product`, labels missing categories `UNKNOWN` with `COALESCE`, and keeps the top 10 by spend.

```sql
SELECT COALESCE(p.category, 'UNKNOWN')         AS category,
       COUNT(*)                                AS purchase_lines,
       COUNT(DISTINCT pl.response_id)          AS customers,
       ROUND(SUM(pl.unit_price * pl.quantity), 2) AS spend_usd,
       ROUND(AVG(pl.unit_price), 2)            AS avg_unit_price
FROM purchase_line pl
JOIN product p ON p.asin = pl.asin
WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
GROUP BY COALESCE(p.category, 'UNKNOWN')
ORDER BY spend_usd DESC
LIMIT 10;
```

| `category` | `purchase_lines` | `customers` | `spend_usd` | `avg_unit_price` |
| --- | ---: | ---: | ---: | ---: |
| UNKNOWN | 85,320 | 4,669 | 2,225,345.38 | 25.07 |
| ABIS_BOOK | 83,086 | 4,186 | 1,281,442.11 | 15.07 |
| GIFT_CARD | 25,941 | 2,573 | 836,261.86 | 30.38 |
| PET_FOOD | 35,881 | 2,012 | 721,592.34 | 17.93 |
| NUTRITIONAL_SUPPLEMENT | 25,440 | 2,672 | 580,319.64 | 21.39 |
| NOTEBOOK_COMPUTER | 985 | 730 | 567,530.39 | 568.88 |
| SHOES | 11,919 | 2,696 | 539,077.89 | 45.01 |
| HEADPHONES | 10,914 | 3,247 | 527,217.97 | 47.10 |
| SHIRT | 25,658 | 3,277 | 482,884.23 | 18.38 |
| PANTS | 14,781 | 2,654 | 377,985.06 | 24.50 |

**Insight.** The largest bucket is `UNKNOWN` ($2.23 M, 5.4% of study-window spend): products whose listings had disappeared by the time of export. Among known categories, books (`ABIS_BOOK`) lead with $1.28 M and are bought by 4,186 of the 5,011 active customers. Notebook computers show how price shapes the ranking: only 985 lines, but $568 K in spend at an average of $569 per unit.

#### Q06 · Spending by price band — *Basic*

**Question.** How are purchase lines and spend split across price bands?
**How it works.** A CASE expression assigns each line to a price band, and GROUP BY totals each band.

```sql
SELECT CASE
         WHEN unit_price < 10  THEN '1. under $10'
         WHEN unit_price < 25  THEN '2. $10 - $24.99'
         WHEN unit_price < 50  THEN '3. $25 - $49.99'
         WHEN unit_price < 100 THEN '4. $50 - $99.99'
         ELSE                       '5. $100 and up'
       END                                   AS price_band,
       COUNT(*)                              AS purchase_lines,
       SUM(quantity)                         AS units,
       ROUND(SUM(unit_price * quantity), 2)  AS spend_usd
FROM purchase_line
WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
GROUP BY price_band
ORDER BY price_band;
```

| `price_band` | `purchase_lines` | `units` | `spend_usd` |
| --- | ---: | ---: | ---: |
| 1. under $10 | 606,330 | 699,324 | 4,276,660.13 |
| 2. $10 - $24.99 | 750,413 | 795,371 | 13,027,807.35 |
| 3. $25 - $49.99 | 265,139 | 276,804 | 9,401,828.98 |
| 4. $50 - $99.99 | 72,617 | 75,450 | 5,195,846.61 |
| 5. $100 and up | 41,616 | 42,980 | 9,336,294.82 |

**Insight.** Items under $25 are 78.1% of all purchase lines but only 42.0% of spend. Items of $100 and more are just 2.4% of lines but 22.6% of spend. Volume comes from cheap everyday goods, while revenue depends heavily on a small number of expensive purchases.

#### Q07 · Top three categories per year — *Advanced*

**Question.** Leaving out unknown and gift-card items, which three categories led each year, and what share did each take?
**How it works.** Ranks categories within each year **without window functions**: a correlated `COUNT(*)` subquery counts the categories that sold more (rank = that count + 1), and another subquery gives the year's total for the share.

```sql
WITH category_year AS (
  SELECT YEAR(pl.order_date) AS order_year,
         p.category,
         SUM(pl.unit_price * pl.quantity) AS spend
  FROM purchase_line pl
  JOIN product p ON p.asin = pl.asin
  WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
    AND p.category IS NOT NULL
    AND p.category NOT LIKE '%GIFT_CARD%'
  GROUP BY YEAR(pl.order_date), p.category
),
ranked AS (
  SELECT c.order_year, c.category, c.spend,
         1 + (SELECT COUNT(*) FROM category_year c2          -- rank = categories that sold more, plus one
              WHERE c2.order_year = c.order_year AND c2.spend > c.spend) AS rank_in_year,
         100 * c.spend / (SELECT SUM(c3.spend) FROM category_year c3
                          WHERE c3.order_year = c.order_year) AS share
  FROM category_year c
)
SELECT order_year, rank_in_year, category,
       ROUND(spend, 2) AS spend_usd,
       ROUND(share, 1) AS share_pct
FROM ranked
WHERE rank_in_year <= 3
ORDER BY order_year, rank_in_year;
```

| `order_year` | `rank_in_year` | `category` | `spend_usd` | `share_pct` |
| ---: | ---: | --- | ---: | ---: |
| 2018 | 1 | ABIS_BOOK | 256,917.07 | 5.4 |
| 2018 | 2 | PET_FOOD | 81,764.76 | 1.7 |
| 2018 | 3 | SHOES | 79,275.06 | 1.7 |
| 2019 | 1 | ABIS_BOOK | 244,409.90 | 4.2 |
| 2019 | 2 | NOTEBOOK_COMPUTER | 112,871.33 | 2.0 |
| 2019 | 3 | PET_FOOD | 104,091.41 | 1.8 |
| 2020 | 1 | ABIS_BOOK | 286,819.29 | 3.4 |
| 2020 | 2 | PET_FOOD | 166,156.74 | 2.0 |
| 2020 | 3 | NUTRITIONAL_SUPPLEMENT | 125,762.42 | 1.5 |
| 2021 | 1 | ABIS_BOOK | 292,517.49 | 2.8 |
| 2021 | 2 | PET_FOOD | 188,120.21 | 1.8 |
| 2021 | 3 | NOTEBOOK_COMPUTER | 160,830.26 | 1.6 |
| 2022 | 1 | ABIS_BOOK | 200,778.36 | 2.4 |
| 2022 | 2 | PET_FOOD | 181,459.22 | 2.1 |
| 2022 | 3 | NUTRITIONAL_SUPPLEMENT | 135,217.70 | 1.6 |

**Insight.** Books ranked first every year, yet their share fell from 5.4% (2018) to 2.4% (2022) as spending spread across more categories. Pet food was second in four of the five years. The remaining top-three slot rotated among shoes (2018), notebook computers (2019, 2021), and nutritional supplements (2020, 2022).

#### Q08 · Pandemic winners: share gains in 2020 — *Advanced*

**Question.** Which categories gained the most share of spending in 2020, the first pandemic year?
**How it works.** Conditional sums split each category's spend into 2019 and 2020 in one scan, scalar subqueries supply each year's total, and the shares are compared.

```sql
WITH category_spend AS (
  SELECT COALESCE(p.category, 'UNKNOWN') AS category,
         SUM(CASE WHEN pl.order_date <  '2020-01-01' THEN pl.unit_price * pl.quantity ELSE 0 END) AS spend_2019,
         SUM(CASE WHEN pl.order_date >= '2020-01-01' THEN pl.unit_price * pl.quantity ELSE 0 END) AS spend_2020
  FROM purchase_line pl
  JOIN product p ON p.asin = pl.asin
  WHERE pl.order_date BETWEEN '2019-01-01' AND '2020-12-31'
  GROUP BY COALESCE(p.category, 'UNKNOWN')
),
shares AS (
  SELECT category, spend_2019, spend_2020,
         100 * spend_2019 / (SELECT SUM(spend_2019) FROM category_spend) AS share_2019,
         100 * spend_2020 / (SELECT SUM(spend_2020) FROM category_spend) AS share_2020
  FROM category_spend
)
SELECT category,
       ROUND(spend_2019, 2) AS spend_2019_usd,
       ROUND(spend_2020, 2) AS spend_2020_usd,
       ROUND(share_2019, 2) AS share_2019_pct,
       ROUND(share_2020, 2) AS share_2020_pct,
       ROUND(share_2020 - share_2019, 2) AS share_change_pts
FROM shares
ORDER BY share_change_pts DESC
LIMIT 10;
```

| `category` | `spend_2019_usd` | `spend_2020_usd` | `share_2019_pct` | `share_2020_pct` | `share_change_pts` |
| --- | ---: | ---: | ---: | ---: | ---: |
| SAFETY_MASK | 200.80 | 28,890.75 | 0.00 | 0.31 | 0.31 |
| CHAIR | 28,587.47 | 69,285.50 | 0.44 | 0.74 | 0.30 |
| DESK | 12,327.62 | 40,186.79 | 0.19 | 0.43 | 0.24 |
| PET_FOOD | 104,091.41 | 166,156.74 | 1.62 | 1.78 | 0.16 |
| COFFEE | 26,976.45 | 53,821.16 | 0.42 | 0.58 | 0.16 |
| AIR_PURIFIER | 8,309.83 | 27,064.55 | 0.13 | 0.29 | 0.16 |
| MONITOR | 34,795.87 | 65,383.47 | 0.54 | 0.70 | 0.16 |
| MEDICATION | 23,728.73 | 48,248.16 | 0.37 | 0.52 | 0.15 |
| DRINK_FLAVORED | 13,955.46 | 32,765.73 | 0.22 | 0.35 | 0.13 |
| VIDEO_GAME_CONSOLE | 23,457.10 | 43,928.13 | 0.36 | 0.47 | 0.11 |

**Insight.** The biggest share gains match the pandemic's work-from-home and health needs: safety masks (from $201 to $28,891), chairs, desks, monitors, coffee, air purifiers, and medication. The absolute share changes are small (at most 0.31 points) because spending is spread across about 1,800 categories.

#### Q23 · Categories that bring buyers back — *Advanced (view)*

**Question.** Which product categories have the highest proportion of buyers who purchased from that category on two or more different days?
**How it works.** The view `vw_waqas_customer_category_activity` holds one row per category and customer with the number of distinct purchase days. `HAVING COUNT(*) >= 100` keeps categories with at least 100 buyers, and a scalar subquery compares each category with the average across those categories.

```sql
CREATE OR REPLACE VIEW vw_waqas_customer_category_activity AS
SELECT p.category,
       pl.response_id,
       COUNT(DISTINCT pl.order_date) AS distinct_purchase_days,
       SUM(pl.unit_price * pl.quantity) AS customer_category_spend
FROM purchase_line pl
JOIN product p
    ON p.asin = pl.asin
WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
  AND p.category IS NOT NULL
  AND p.category NOT LIKE '%GIFT_CARD%'
GROUP BY p.category, pl.response_id;

WITH category_repeat AS (
    SELECT category,
           COUNT(*) AS category_buyers,
           SUM(CASE WHEN distinct_purchase_days >= 2 THEN 1 ELSE 0 END)
               AS repeat_category_buyers,
           ROUND(AVG(customer_category_spend), 2)
               AS average_spend_per_buyer_usd
    FROM vw_waqas_customer_category_activity
    GROUP BY category
    HAVING COUNT(*) >= 100
)
SELECT category,
       category_buyers,
       repeat_category_buyers,
       ROUND(100.0 * repeat_category_buyers / category_buyers, 1)
           AS repeat_category_buyer_pct,
       CASE
           WHEN 100.0 * repeat_category_buyers / category_buyers > (
               SELECT AVG(100.0 * repeat_category_buyers / category_buyers)
               FROM category_repeat
           ) THEN 'Above eligible-category average'
           ELSE 'At or below eligible-category average'
       END AS comparison_to_eligible_category_average,
       average_spend_per_buyer_usd
FROM category_repeat
ORDER BY repeat_category_buyer_pct DESC, category_buyers DESC, category
LIMIT 15;
```

| `category` | `category_buyers` | `repeat_category_buyers` | `repeat_category_buyer_pct` | `comparison_to_eligible_category_average` | `average_spend_per_buyer_usd` |
| --- | ---: | ---: | ---: | --- | ---: |
| ABIS_BOOK | 4,186 | 3,609 | 86.2 | Above eligible-category average | 306.13 |
| PET_FOOD | 2,012 | 1,549 | 77.0 | Above eligible-category average | 358.64 |
| SHIRT | 3,277 | 2,440 | 74.5 | Above eligible-category average | 147.36 |
| NUTRITIONAL_SUPPLEMENT | 2,672 | 1,986 | 74.3 | Above eligible-category average | 217.19 |
| ELECTRONIC_CABLE | 3,454 | 2,510 | 72.7 | Above eligible-category average | 60.92 |
| CELLULAR_PHONE_CASE | 3,402 | 2,436 | 71.6 | Above eligible-category average | 63.31 |
| PANTS | 2,654 | 1,824 | 68.7 | Above eligible-category average | 142.42 |
| HEALTH_PERSONAL_CARE | 3,148 | 2,155 | 68.5 | Above eligible-category average | 91.49 |
| MEDICATION | 2,372 | 1,604 | 67.6 | Above eligible-category average | 88.02 |
| SKIN_MOISTURIZER | 2,603 | 1,749 | 67.2 | Above eligible-category average | 75.13 |
| SHOES | 2,696 | 1,809 | 67.1 | Above eligible-category average | 199.95 |
| HEADPHONES | 3,247 | 2,169 | 66.8 | Above eligible-category average | 162.37 |
| ANIMAL_LITTER | 639 | 426 | 66.7 | Above eligible-category average | 146.65 |
| VITAMIN | 1,859 | 1,232 | 66.3 | Above eligible-category average | 95.12 |
| PET_SUPPLIES | 2,039 | 1,324 | 64.9 | Above eligible-category average | 88.70 |

**Insight.** Books have the most loyal buyers: 86.2% of the 4,186 book buyers bought books on at least two different days. Pet food (77.0%) combines high loyalty with the highest spend per buyer in the list ($358.64). Shirts, nutritional supplements, electronic cables, and phone cases follow (71.6–74.5%) — natural candidates for reorder reminders.

#### Q24 · Top three categories in each shipping region — *Advanced*

**Question.** Which three product categories produced the most revenue in each U.S. Census region of the shipping address?
**How it works.** A five-table join (`purchase_line → product`, and `purchase_line → state → census_division → census_region`). `DENSE_RANK()` partitioned by region ranks categories, and a window `SUM()` over the same partition gives each region's total for the share.

```sql
WITH region_category_spend AS (
    SELECT r.region_name AS shipping_region,
           p.category,
           COUNT(DISTINCT pl.response_id) AS category_buyers,
           SUM(pl.unit_price * pl.quantity) AS category_spend
    FROM purchase_line pl
    JOIN product p
        ON p.asin = pl.asin
    JOIN state s
        ON s.state_code = pl.ship_state_code
    JOIN census_division d
        ON d.division_id = s.division_id
    JOIN census_region r
        ON r.region_id = d.region_id
    WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
      AND p.category IS NOT NULL
      AND p.category NOT LIKE '%GIFT_CARD%'
    GROUP BY r.region_name, p.category
),
regional_ranks AS (
    SELECT shipping_region,
           category,
           category_buyers,
           category_spend,
           DENSE_RANK() OVER (
               PARTITION BY shipping_region
               ORDER BY category_spend DESC
           ) AS category_rank,
           SUM(category_spend) OVER (
               PARTITION BY shipping_region
           ) AS total_region_category_spend
    FROM region_category_spend
)
SELECT shipping_region,
       category_rank,
       category,
       category_buyers,
       ROUND(category_spend, 2) AS category_spend_usd,
       CASE
           WHEN total_region_category_spend = 0 THEN NULL
           ELSE ROUND(100.0 * category_spend /
                      total_region_category_spend, 1)
       END AS share_of_region_spend_pct
FROM regional_ranks
WHERE category_rank <= 3
ORDER BY shipping_region, category_rank, category;
```

| `shipping_region` | `category_rank` | `category` | `category_buyers` | `category_spend_usd` | `share_of_region_spend_pct` |
| --- | ---: | --- | ---: | ---: | ---: |
| Midwest | 1 | ABIS_BOOK | 1,173 | 311,637.26 | 3.9 |
| Midwest | 2 | PET_FOOD | 496 | 148,753.09 | 1.8 |
| Midwest | 3 | SHOES | 637 | 120,110.41 | 1.5 |
| Northeast | 1 | ABIS_BOOK | 1,005 | 235,739.88 | 3.4 |
| Northeast | 2 | PET_FOOD | 377 | 136,571.96 | 2.0 |
| Northeast | 3 | NUTRITIONAL_SUPPLEMENT | 530 | 122,588.45 | 1.8 |
| South | 1 | ABIS_BOOK | 1,841 | 441,095.24 | 3.3 |
| South | 2 | PET_FOOD | 801 | 273,990.10 | 2.0 |
| South | 3 | NOTEBOOK_COMPUTER | 268 | 201,698.06 | 1.5 |
| West | 1 | ABIS_BOOK | 1,149 | 254,673.81 | 3.1 |
| West | 2 | PET_FOOD | 437 | 149,428.82 | 1.8 |
| West | 3 | NUTRITIONAL_SUPPLEMENT | 628 | 136,918.05 | 1.7 |

**Insight.** National taste is remarkably uniform: books are first and pet food second in all four regions. Regions differ only in third place — shoes in the Midwest, nutritional supplements in the Northeast and West, notebook computers in the South. No category exceeds 3.9% of a region's spend, which shows a long tail of purchases.

#### Q25 · Categories bought in multiples — *Advanced*

**Question.** Which established product categories most often have purchase lines containing multiple units (quantity ≥ 2)?
**How it works.** Conditional aggregation counts multi-unit lines per category, a CTE keeps categories with at least 500 lines, and `DENSE_RANK()` orders them by multi-unit rate (ties share a rank).

```sql
WITH category_line_metrics AS (
    SELECT p.category,
           COUNT(*) AS purchase_lines,
           SUM(CASE WHEN pl.quantity >= 2 THEN 1 ELSE 0 END)
               AS multi_unit_lines,
           SUM(pl.quantity) AS units_purchased
    FROM purchase_line pl
    JOIN product p
        ON p.asin = pl.asin
    WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
      AND pl.quantity > 0
      AND p.category IS NOT NULL
      AND p.category NOT LIKE '%GIFT_CARD%'
    GROUP BY p.category
),
eligible_categories AS (
    SELECT category,
           purchase_lines,
           multi_unit_lines,
           units_purchased,
           100.0 * multi_unit_lines / purchase_lines AS multi_unit_pct
    FROM category_line_metrics
    WHERE purchase_lines >= 500
)
SELECT DENSE_RANK() OVER (
           ORDER BY multi_unit_pct DESC
       ) AS category_rank,
       category,
       purchase_lines,
       multi_unit_lines,
       units_purchased,
       ROUND(multi_unit_pct, 1) AS multi_unit_purchase_line_pct
FROM eligible_categories
ORDER BY category_rank, category
LIMIT 15;
```

| `category_rank` | `category` | `purchase_lines` | `multi_unit_lines` | `units_purchased` | `multi_unit_purchase_line_pct` |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | DAIRY_BASED_YOGURT | 1,772 | 680 | 2,952 | 38.4 |
| 2 | PACKAGED_SOUP_AND_STEW | 3,838 | 1,121 | 6,186 | 29.2 |
| 3 | LEGUME | 2,087 | 570 | 3,106 | 27.3 |
| 4 | RICE_MIX | 699 | 178 | 1,070 | 25.5 |
| 5 | FISH | 1,910 | 469 | 2,787 | 24.6 |
| 6 | WALL_PLATE | 648 | 159 | 996 | 24.5 |
| 7 | WATER | 4,487 | 1,081 | 6,184 | 24.1 |
| 8 | PIZZA | 668 | 157 | 867 | 23.5 |
| 9 | JERKY | 2,092 | 489 | 3,173 | 23.4 |
| 10 | NOODLE | 3,534 | 806 | 5,205 | 22.8 |
| 11 | PHOTOGRAPHIC_FILM | 519 | 106 | 638 | 20.4 |
| 12 | FOOD | 11,601 | 2,320 | 15,665 | 20.0 |
| 13 | FABRIC | 769 | 141 | 1,045 | 18.3 |
| 14 | CURTAIN | 4,321 | 772 | 5,483 | 17.9 |
| 15 | GAS_SMOKE_FIRE_ALARM | 668 | 118 | 856 | 17.7 |

**Insight.** Pantry and grocery items dominate multi-unit buying: yogurt (38.4% of lines), packaged soup (29.2%), legumes, rice mixes, fish, water, and noodles. Some non-food items also appear because they are naturally bought in sets — wall plates, curtains, and smoke alarms. These categories suit multipacks and bundle discounts.

---

### 6.4 Manomay Subban Narasimha — customer spending and retention (Q09–Q12, Q17–Q19)

#### Q09 · Spending by income bracket — *Basic*

**Question.** How much does a customer spend per year in each income bracket?
**How it works.** Joins customers to their purchases, groups by income bracket, annualizes spend (58 months in the window × 12), and sorts the brackets in income order with `ORDER BY CASE`.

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

**Insight.** Spend per customer rises steadily with income, from $1,055 a year (under $25 K) to $2,753 ($150 K or more) — 2.6 times as much. The middle brackets ($25 K–$75 K) have the most customers and together contribute $15.5 M.

#### Q10 · Do frequent shoppers really shop more often? — *Basic*

**Question.** Do customers who say they order often really shop on more days?
**How it works.** `COUNT(DISTINCT pl.response_id, pl.order_date)` counts customer-days, so several items bought on one day count once. It is divided by customers and months.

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

**Insight.** Self-reports agree with behavior: the three frequency groups shop on 1.6, 4.0, and 6.7 distinct days a month and spend $1,030, $2,525, and $4,365 a year. Even the "more than 10 times per month" group averages under 7 shopping days, which suggests people count deliveries rather than shopping days, or overestimate.

#### Q11 · How concentrated is spending? — *Advanced*

**Question.** How concentrated is spending, and what share comes from the top 10% of customers?
**How it works.** Totals spend per customer, ranks customers with `RANK() OVER (ORDER BY spend DESC)`, and buckets the ranks into deciles with CASE and a scalar subquery for the customer count.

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

**Insight.** The top 10% of customers (501 people, each spending at least $19,053 over the window) account for 36.2% of all spend; the top 20% account for 55.2%. The bottom half of customers contribute only 14.0%. Keeping the heaviest buyers matters far more than any single customer acquisition.

#### Q12 · Heavy buyers within each age group — *Advanced*

**Question.** In each age group, how many customers spend at least twice their group's average?
**How it works.** One CTE totals spend per customer, another averages it per age group, and a **correlated scalar subquery** counts each group's customers above twice that average.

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

**Insight.** Average total spend peaks for ages 35–44 ($10,088) and 45–54 ($10,235) and is lowest for 18–24 ($4,894). In every group, roughly one customer in seven or eight (11–15%) is a heavy buyer, so spending concentration is not specific to one age group.

#### Q17 · Top categories within each income bracket — *Advanced (view)*

**Question.** Which three product categories generate the most spending within each income bracket?
**How it works.** The view `vw_income_category_spend` joins three tables (`customer`, `purchase_line`, `product`) and aggregates spend per bracket and category. `DENSE_RANK()` and a window `SUM()`, both partitioned by bracket, give the rank and the share.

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

**Insight.** Books lead every bracket (3.0–4.3% of bracket spend), and pet food is in every bracket's top three. Notebook computers make the top three only in the brackets under $75 K (and among those who preferred not to say), where a single laptop is a larger share of spending. Shoes appear in the two brackets above $100 K.

#### Q18 · Year-over-year spending per customer by age group — *Advanced*

**Question.** How did average annual spending per purchasing customer change year over year across age groups from 2018 to 2021?
**How it works.** A CTE computes spend per customer by age group and year. `LAG()` partitioned by age group fetches the previous year's value, and the CASE guards make sure the previous row really is the previous year.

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

**Insight.** Every age group had its largest increase in 2020, led by 18–24 (+55.4%), 45–54 (+40.5%), and 25–34 (+40.3%). The youngest group grew the most over the period ($664 → $1,485, 2.2 times), although it still spends the least. By 2021, the 35–44 group spent the most per customer ($2,764).

#### Q19 · Next-year retention by age group — *Advanced*

**Question.** What percentage of customers who purchased in a given year returned the following year, by age group?
**How it works.** A CTE lists distinct (customer, year) pairs. A correlated `EXISTS` subquery flags customers who also appear in the following year, and the flags are averaged per cohort and age group.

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

**Insight.** Retention is very high — 95.5% to 99.3% — and it rose over time; the 2020 → 2021 cohorts are all at 97.8% or higher. The youngest buyers had the lowest retention in 2018 (95.5%). These rates partly reflect how participants were recruited: they joined the study later as active Amazon users (the survey asks about 2021 events), so people who stopped shopping earlier are under-represented — a survivorship bias.


---

<!-- ▼ SLOT 09 · OWNER: Kashif · paste 09_kashif_queries.md (from your *_PART.md) below this line ▼ -->

### 6.5 Kashif Ahmed Mohammed — geography and life events (Q13–Q16, Q26–Q28)

#### Q13 · Spending by shipping region — *Basic*

**Question.** Where do orders ship? What is the spend by Census region of the shipping address?
**How it works.** Four-table `LEFT JOIN` (`purchase_line → state → census_division → census_region`) so that lines with no shipping address are kept. CASE and COALESCE label unshipped lines and Puerto Rico, which has no Census region.

```sql
SELECT COALESCE(r.region_name,
                CASE WHEN pl.ship_state_code IS NULL THEN 'Not shipped (digital / gift card)'
                     ELSE 'Puerto Rico (no Census region)' END) AS ship_region,
       COUNT(*)                                AS purchase_lines,
       COUNT(DISTINCT pl.response_id)          AS customers,
       ROUND(SUM(pl.unit_price * pl.quantity), 2) AS spend_usd
FROM purchase_line pl
LEFT JOIN state s           ON s.state_code  = pl.ship_state_code   -- LEFT JOIN keeps unshipped lines
LEFT JOIN census_division d ON d.division_id = s.division_id
LEFT JOIN census_region r   ON r.region_id   = d.region_id
WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
GROUP BY ship_region
ORDER BY spend_usd DESC;
```

| `ship_region` | `purchase_lines` | `customers` | `spend_usd` |
| --- | ---: | ---: | ---: |
| South | 606,790 | 2,743 | 14,380,469.64 |
| West | 366,571 | 1,774 | 8,810,891.52 |
| Midwest | 365,629 | 1,709 | 8,563,432.86 |
| Northeast | 315,279 | 1,480 | 7,359,653.31 |
| Not shipped (digital / gift card) | 81,810 | 3,647 | 2,122,952.13 |
| Puerto Rico (no Census region) | 36 | 10 | 1,038.43 |

**Insight.** The South receives the most spending (34.9%), followed by the West (21.4%), the Midwest (20.8%), and the Northeast (17.8%). Unshipped digital and gift-card purchases account for 5.1% of spend and were bought by 3,647 customers. Puerto Rico is negligible (36 lines).

#### Q14 · Do customers who moved ship out of state more? — *Basic*

**Question.** Do customers who moved in 2021 ship outside their current state more often?
**How it works.** A `LEFT JOIN` to `customer_life_change`, restricted to "Moved place of residence", splits customers into movers and non-movers. The average of a 0/1 CASE gives the share of lines shipped outside the state they currently live in.

```sql
SELECT CASE WHEN lc.response_id IS NULL THEN 'Did not move in 2021' ELSE 'Moved in 2021' END AS customer_group,
       COUNT(DISTINCT c.response_id) AS customers,
       COUNT(*)                      AS shipped_lines,
       ROUND(100 * AVG(CASE WHEN pl.ship_state_code <> c.state_code THEN 1 ELSE 0 END), 1)
                                     AS pct_shipped_outside_current_state
FROM purchase_line pl
JOIN customer c ON c.response_id = pl.response_id
LEFT JOIN customer_life_change lc
       ON lc.response_id = c.response_id AND lc.life_change = 'Moved place of residence'
WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
  AND pl.ship_state_code IS NOT NULL
  AND c.state_code IS NOT NULL                 -- two respondents live outside the US
GROUP BY customer_group;
```

| `customer_group` | `customers` | `shipped_lines` | `pct_shipped_outside_current_state` |
| --- | ---: | ---: | ---: |
| Did not move in 2021 | 3,879 | 1,324,254 | 5.9 |
| Moved in 2021 | 1,070 | 329,341 | 21.6 |

**Insight.** Movers ship outside their current state on 21.6% of lines, 3.7 times the 5.9% rate of non-movers. This is expected — before moving, they shipped to their old state — and it shows a key data limitation: the survey records the state of residence *at survey time*, not at the time of each purchase.

#### Q15 · How long until customers rebuy the same product? — *Advanced*

**Question.** When customers rebuy the same product, how many months pass between purchases?
**How it works.** A CTE keeps (customer, product) pairs bought on at least two different days (`HAVING`) and measures the span from the first to the last purchase in calendar months. The pairs are aggregated *before* joining to `product`, which avoids a fan-out.

```sql
WITH repeats AS (            -- one row per customer and product bought on two or more different days
  SELECT response_id, asin,
         COUNT(DISTINCT order_date) - 1 AS repeat_purchases,
         -- months from the first to the last purchase, counted by calendar month
         (YEAR(MAX(order_date)) * 12 + MONTH(MAX(order_date)))
           - (YEAR(MIN(order_date)) * 12 + MONTH(MIN(order_date))) AS months_first_to_last
  FROM purchase_line
  WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
  GROUP BY response_id, asin
  HAVING COUNT(DISTINCT order_date) >= 2
)
SELECT p.category,
       COUNT(DISTINCT r.response_id) AS repeat_customers,
       SUM(r.repeat_purchases)       AS repeat_purchases,
       -- the gaps between purchases add up to first-to-last, so this is the average gap
       ROUND(SUM(r.months_first_to_last) / SUM(r.repeat_purchases), 1) AS avg_months_between
FROM repeats r
JOIN product p ON p.asin = r.asin            -- aggregate first, then join (no fan-out)
WHERE p.category IS NOT NULL
GROUP BY p.category
HAVING SUM(r.repeat_purchases) >= 100
ORDER BY repeat_purchases DESC
LIMIT 10;
```

| `category` | `repeat_customers` | `repeat_purchases` | `avg_months_between` |
| --- | ---: | ---: | ---: |
| PET_FOOD | 1,185 | 21,109 | 2.4 |
| GIFT_CARD | 1,211 | 11,525 | 2.7 |
| NUTRITIONAL_SUPPLEMENT | 1,298 | 10,841 | 3.6 |
| COFFEE | 626 | 5,109 | 2.5 |
| DRINK_FLAVORED | 508 | 4,948 | 2.0 |
| VEGETABLE | 348 | 4,875 | 2.5 |
| MEDICATION | 830 | 4,846 | 4.6 |
| VITAMIN | 783 | 4,152 | 4.6 |
| FOOD | 492 | 4,084 | 2.6 |
| FRUIT | 302 | 3,861 | 2.2 |

**Insight.** Pet food is the most repurchased category (21,109 repeat purchases by 1,185 customers, every 2.4 months on average). Drinks (2.0 months) and fruit (2.2) have the shortest cycles; medication and vitamins the longest (4.6). These intervals could set the timing of subscription or reminder offers. Gift cards are also bought repeatedly (every 2.7 months).

#### Q16 · Which customers are slipping? — *Advanced*

**Question.** What share of customers saw their January–October 2022 spending fall by half or more compared with the same months of 2019–2021?
**How it works.** Conditional sums compute each customer's average Jan–Oct spend for 2019–2021 and their Jan–Oct 2022 spend in one scan. CASE flags "slipping" customers, and a correlated `EXISTS` subquery groups them by whether they reported losing a job in 2021.

```sql
WITH jan_oct AS (
  SELECT response_id,
         SUM(CASE WHEN order_date BETWEEN '2019-01-01' AND '2021-12-31' AND MONTH(order_date) <= 10
                  THEN unit_price * quantity ELSE 0 END) / 3                        AS avg_jan_oct_2019_2021,
         SUM(CASE WHEN order_date >= '2022-01-01' THEN unit_price * quantity ELSE 0 END) AS jan_oct_2022
  FROM purchase_line
  WHERE order_date BETWEEN '2018-01-01' AND '2022-10-31'
  GROUP BY response_id

),
flagged AS (
  SELECT j.avg_jan_oct_2019_2021, j.jan_oct_2022,
         CASE WHEN j.jan_oct_2022 <= 0.5 * j.avg_jan_oct_2019_2021 THEN 1 ELSE 0 END AS slipping,
         CASE WHEN EXISTS (SELECT 1 FROM customer_life_change lc
                           WHERE lc.response_id = j.response_id AND lc.life_change = 'Lost a job')
              THEN 'Lost a job in 2021' ELSE 'No job loss reported' END AS customer_group
  FROM jan_oct j
  WHERE j.avg_jan_oct_2019_2021 > 0
)
SELECT customer_group,
       COUNT(*)                          AS customers,
       SUM(slipping)                     AS slipping_customers,
       ROUND(100 * AVG(slipping), 1)     AS pct_slipping,
       ROUND(AVG(avg_jan_oct_2019_2021), 2) AS avg_jan_oct_spend_2019_2021,
       ROUND(AVG(jan_oct_2022), 2)       AS avg_jan_oct_spend_2022
FROM flagged
GROUP BY customer_group;
```

| `customer_group` | `customers` | `slipping_customers` | `pct_slipping` | `avg_jan_oct_spend_2019_2021` | `avg_jan_oct_spend_2022` |
| --- | ---: | ---: | ---: | ---: | ---: |
| No job loss reported | 4,350 | 733 | 16.9 | 1,419.22 | 1,800.69 |
| Lost a job in 2021 | 584 | 147 | 25.2 | 1,414.00 | 1,674.00 |

**Insight.** 25.2% of customers who lost a job in 2021 were slipping in 2022, compared with 16.9% of the others. Yet average 2022 spending rose in *both* groups, so the decline is concentrated in a subset of customers — exactly the group a retention campaign would target. This is an association, not proof that the job loss caused the drop.

#### Q26 · Out-of-state shipping by home region — *Advanced (view)*

**Question.** How often are shipments sent outside the customer's current state of residence, by the customer's home Census region?
**How it works.** The view `vw_kashif_home_region_shipping` joins five tables (`customer → state → census_division → census_region`, plus `purchase_line`) and uses conditional sums to count out-of-state lines and spend. The query turns these into percentages.

```sql
CREATE OR REPLACE VIEW vw_kashif_home_region_shipping AS
SELECT r.region_name AS customer_home_region,
       COUNT(*) AS shipped_purchase_lines,
       COUNT(DISTINCT c.response_id) AS customers_with_shipped_lines,
       SUM(CASE
           WHEN pl.ship_state_code <> c.state_code THEN 1
           ELSE 0
       END) AS out_of_state_lines,
       SUM(pl.unit_price * pl.quantity) AS shipped_spend,
       SUM(CASE
           WHEN pl.ship_state_code <> c.state_code
               THEN pl.unit_price * pl.quantity
           ELSE 0
       END) AS out_of_state_spend
FROM customer c
JOIN state s
    ON s.state_code = c.state_code
JOIN census_division d
    ON d.division_id = s.division_id
JOIN census_region r
    ON r.region_id = d.region_id
JOIN purchase_line pl
    ON pl.response_id = c.response_id
WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
  AND pl.ship_state_code IS NOT NULL
GROUP BY r.region_name;

SELECT customer_home_region,
       customers_with_shipped_lines,
       shipped_purchase_lines,
       out_of_state_lines,
       ROUND(100.0 * out_of_state_lines / shipped_purchase_lines, 1)
           AS out_of_state_lines_pct,
       ROUND(shipped_spend, 2) AS shipped_spend_usd,
       CASE
           WHEN shipped_spend = 0 THEN NULL
           ELSE ROUND(100.0 * out_of_state_spend / shipped_spend, 1)
       END AS out_of_state_spend_pct
FROM vw_kashif_home_region_shipping
ORDER BY out_of_state_lines_pct DESC, customer_home_region;
```

| `customer_home_region` | `customers_with_shipped_lines` | `shipped_purchase_lines` | `out_of_state_lines` | `out_of_state_lines_pct` | `shipped_spend_usd` | `out_of_state_spend_pct` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| West | 1,076 | 375,440 | 40,260 | 10.7 | 8,927,612.89 | 10.6 |
| South | 1,865 | 614,493 | 61,723 | 10.0 | 14,640,304.96 | 11.4 |
| Midwest | 1,104 | 358,373 | 25,635 | 7.2 | 8,369,404.97 | 7.1 |
| Northeast | 904 | 305,289 | 21,876 | 7.2 | 7,158,175.88 | 7.9 |

**Insight.** About 7–11% of shipped lines go to another state. The rate is highest for customers living in the West (10.7%) and South (10.0%) and lowest in the Midwest and Northeast (7.2%). The spend shares are similar (7.1–11.4%), so out-of-state orders are neither unusually cheap nor unusually expensive.

#### Q27 · Did movers change their spending more? — *Advanced*

**Question.** Among customers who purchased in both 2020 and 2021, did average spending change differently for customers who reported a move in 2021?
**How it works.** Conditional aggregation computes each customer's 2020 and 2021 spend and line counts. The CTE keeps customers active in both years, and a correlated `EXISTS` subquery labels movers.

```sql
WITH annual_customer_spend AS (
    SELECT pl.response_id,
           SUM(CASE
               WHEN pl.order_date < '2021-01-01'
                   THEN pl.unit_price * pl.quantity
               ELSE 0
           END) AS spend_2020,
           SUM(CASE
               WHEN pl.order_date >= '2021-01-01'
                   THEN pl.unit_price * pl.quantity
               ELSE 0
           END) AS spend_2021,
           SUM(CASE WHEN pl.order_date < '2021-01-01' THEN 1 ELSE 0 END)
               AS lines_2020,
           SUM(CASE WHEN pl.order_date >= '2021-01-01' THEN 1 ELSE 0 END)
               AS lines_2021
    FROM purchase_line pl
    WHERE pl.order_date BETWEEN '2020-01-01' AND '2021-12-31'
    GROUP BY pl.response_id
),
matched_customers AS (
    SELECT s.response_id,
           s.spend_2020,
           s.spend_2021,
           CASE
               WHEN EXISTS (
                   SELECT 1
                   FROM customer_life_change lc
                   WHERE lc.response_id = s.response_id
                     AND lc.life_change = 'Moved place of residence'
               ) THEN 'Reported move in 2021'
               ELSE 'No move reported in 2021'
           END AS moving_group
    FROM annual_customer_spend s
    WHERE s.lines_2020 > 0
      AND s.lines_2021 > 0
),
move_group_summary AS (
    SELECT moving_group,
           COUNT(*) AS customers_active_both_years,
           AVG(spend_2020) AS avg_spend_2020,
           AVG(spend_2021) AS avg_spend_2021
    FROM matched_customers
    GROUP BY moving_group
)
SELECT moving_group,
       customers_active_both_years,
       ROUND(avg_spend_2020, 2) AS avg_spend_2020_usd,
       ROUND(avg_spend_2021, 2) AS avg_spend_2021_usd,
       ROUND(avg_spend_2021 - avg_spend_2020, 2)
           AS average_spend_change_usd,
       CASE
           WHEN avg_spend_2020 = 0 THEN NULL
           ELSE ROUND(100.0 * (avg_spend_2021 - avg_spend_2020)
                      / avg_spend_2020, 1)
       END AS change_in_average_spend_pct
FROM move_group_summary
ORDER BY moving_group;
```

| `moving_group` | `customers_active_both_years` | `avg_spend_2020_usd` | `avg_spend_2021_usd` | `average_spend_change_usd` | `change_in_average_spend_pct` |
| --- | ---: | ---: | ---: | ---: | ---: |
| No move reported in 2021 | 3661 | 2,035.80 | 2,382.34 | 346.54 | 17.0 |
| Reported move in 2021 | 981 | 1,898.19 | 2,327.72 | 429.53 | 22.6 |

**Insight.** Of 4,642 customers active in both years, movers increased average spending by 22.6% (+$430), compared with 17.0% (+$347) for non-movers. Movers started lower in 2020 ($1,898 vs. $2,036) and nearly closed the gap in 2021. This is consistent with — though it does not prove — moving-related purchases such as furniture and household goods.

#### Q28 · Customers shipping to several states — *Advanced*

**Question.** What percentage of customers with a known U.S. home region had purchases shipped to more than one state or territory code?
**How it works.** A five-table join counts distinct shipping states per customer in a CTE. A second CTE aggregates by home region, and `DENSE_RANK()` orders the regions.

```sql
WITH shipping_breadth AS (
    SELECT c.response_id,
           r.region_name AS customer_home_region,
           COUNT(DISTINCT pl.ship_state_code) AS distinct_ship_state_codes
    FROM customer c
    JOIN state s
        ON s.state_code = c.state_code
    JOIN census_division d
        ON d.division_id = s.division_id
    JOIN census_region r
        ON r.region_id = d.region_id
    JOIN purchase_line pl
        ON pl.response_id = c.response_id
    WHERE pl.order_date BETWEEN '2018-01-01' AND '2022-10-31'
      AND pl.ship_state_code IS NOT NULL
    GROUP BY c.response_id, r.region_name
),
region_shipping_metrics AS (
    SELECT customer_home_region,
           COUNT(*) AS customers_with_shipping_addresses,
           SUM(CASE
               WHEN distinct_ship_state_codes >= 2 THEN 1
               ELSE 0
           END) AS multi_state_shipping_customers,
           100.0 * AVG(CASE
               WHEN distinct_ship_state_codes >= 2 THEN 1
               ELSE 0
           END) AS multi_state_shipping_customer_pct,
           AVG(distinct_ship_state_codes) AS avg_shipping_state_codes_per_customer
    FROM shipping_breadth
    GROUP BY customer_home_region
)
SELECT DENSE_RANK() OVER (
           ORDER BY multi_state_shipping_customer_pct DESC
       ) AS region_rank,
       customer_home_region,
       customers_with_shipping_addresses,
       multi_state_shipping_customers,
       ROUND(multi_state_shipping_customer_pct, 1)
           AS multi_state_shipping_customer_pct,
       ROUND(avg_shipping_state_codes_per_customer, 2)
           AS avg_shipping_state_codes_per_customer
FROM region_shipping_metrics
ORDER BY region_rank, customer_home_region;
```

| `region_rank` | `customer_home_region` | `customers_with_shipping_addresses` | `multi_state_shipping_customers` | `multi_state_shipping_customer_pct` | `avg_shipping_state_codes_per_customer` |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | Northeast | 904 | 499 | 55.2 | 2.31 |
| 2 | West | 1,076 | 588 | 54.6 | 2.23 |
| 3 | South | 1,865 | 1,005 | 53.9 | 2.23 |
| 4 | Midwest | 1,104 | 593 | 53.7 | 2.07 |

**Insight.** More than half of the customers in every region shipped to at least two states (53.7–55.2%). The Northeast ranks first in both share and breadth (2.31 states per customer), the Midwest last (2.07). Multi-state shipping — likely reflecting gifts and moves — is the norm rather than the exception.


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
| Optimizer cost estimate | 206,636 | 22,067 |
| `Extra` | `Using where` | `Using where; Using index` (no table lookups) |
| `EXPLAIN ANALYZE` actual time | **977 ms** (table scan of 1.85 M rows) | **42.9 ms** (index range scan of 38,328 rows) |
| Wall-clock time, three runs | 0.75 / 0.75 / 0.73 s | 0.04 / 0.04 / 0.04 s |
| Result | 38,328 lines · 3,726 customers · $935,793.58 | identical |

The `EXPLAIN ANALYZE` plan without the index (full table scan):

```text
-> Aggregate: sum((purchase_line.unit_price * purchase_line.quantity)), count(0), count(distinct purchase_line.response_id)  (actual time=977..977 rows=1 loops=1)
    -> Filter: ((purchase_line.order_date >= DATE'2022-10-01') and (purchase_line.order_date < DATE'2022-11-01'))  (actual time=0.877..946 rows=38328 loops=1)
        -> Table scan on purchase_line  (actual time=0.616..758 rows=1.85e+6 loops=1)
```

The `EXPLAIN ANALYZE` plan with the index:

```text
-> Aggregate: sum((purchase_line.unit_price * purchase_line.quantity)), count(0), count(distinct purchase_line.response_id)  (actual time=42.9..42.9 rows=1 loops=1)
    -> Filter: ((purchase_line.order_date >= DATE'2022-10-01') and (purchase_line.order_date < DATE'2022-11-01'))  (actual time=0.752..24.9 rows=38328 loops=1)
        -> Covering index range scan on purchase_line using idx_pl_order_date_cover_spend over ('2022-10-01' <= order_date < '2022-11-01')  (actual time=0.75..18.6 rows=38328 loops=1)
```

**Interpretation.** The index turns a scan of 1.85 million rows into a range scan of the 38 thousand rows in the month — about **23 times faster** — and because it *covers* the query, MySQL never reads the table rows. The trade-offs are extra storage and slower inserts, which suit this read-mostly analytical database. Queries that aggregate the whole five-year window benefit less, because they must read most rows anyway.

<!-- ▲ END SLOT 10 ▲ -->

---

## 7. Interactive App / Dashboard

### 7.1 Architecture

The dashboard is a **Streamlit** web app that queries MySQL live; no query results are precomputed or exported.

```text
MySQL 8 (amazon_ecommerce)
   │  PyMySQL, read-only SELECTs; connection settings from dashboard/.env (python-dotenv)
   ▼
dashboard/db.py  — query(sql) → pandas DataFrame, cached 15 min with st.cache_data
   ▼
dashboard/<Member>/dashboard.py — render(): runs that member's SQL verbatim from 06_analytical_queries.sql,
   │                                   converts types, builds Altair charts, tables and controls
   ▼
dashboard/app.py — page layout + sidebar radio that loads the selected member's module
```

- **Separation of concerns.** The SQL lives in the `.sql` scripts and is copied verbatim into each section, so the charts show exactly what the reported queries return. Python only shapes data types for charting.
- **Isolation.** Each member's section is its own module with a `render()` function, so an error in one section cannot break another. Mourya's module also uses its own connection helper and per-chart error handling, so it runs even if shared code changes. It can also run on its own with `streamlit run dashboard/Mourya/dashboard.py`.
- **Views.** Q21 and Q26 read the views created by `06_analytical_queries.sql`. If a view is missing, the dashboard shows the exact `CREATE VIEW` statement instead of crashing.
- **Stack.** Streamlit 1.67, Altair 6.3, pandas 2.3, PyMySQL 1.2, python-dotenv 1.2 (pinned in `dashboard/requirements.txt`).

### 7.2 Visualizations

| # | Member | Query | Visualization | Interactivity |
| ---: | --- | --- | --- | --- |
| 1 | Manomay | Q18 | Line chart of annual spend per customer by age group; alternate grouped bar chart of year-over-year change | Metric toggle, tooltips |
| 2 | Manomay | Q19 | Heatmap of next-year retention (age group × base year) | Tooltips |
| 3 | Mourya | Q20 | Line chart of monthly spending (48 months); alternate bar chart of month-over-month change | Metric toggle, tooltips |
| 4 | Mourya | Q21 | Month × year heatmap of the repeat-day customer share | Tooltips, top-ranked-months table |
| 5 | Kashif | Q26 | Bar chart of out-of-state shipping by home region | Lines-vs-spend toggle, tooltips |
| 6 | Kashif | Q28 | Bar chart of multi-state shipping customers by region | Tooltips |
| 7 | Waqas | Q24 | Horizontal bar chart of the top categories in a shipping region | Region selector, revenue-vs-share toggle |
| 8 | Waqas | Q25 | Ranked bar chart of multi-unit purchase rates | Tooltips |

Every section also has expandable "Full query results" tables showing the unmodified SQL output.

### 7.3 Screenshots

![Figure 3. Dashboard — Manomay: Q18 spending per customer by age group and Q19 retention heatmap.](/docs/figures/dashboard_manomay.png)

*Figure 3. Manomay's section: Q18 line chart and Q19 retention heatmap.*

![Figure 4. Dashboard — Mourya: Q20 monthly spending and Q21 repeat-shopping heatmap.](/docs/figures/dashboard_mourya.png)

*Figure 4. Mourya's section: Q20 monthly spending and Q21 repeat-day heatmap.*

![Figure 5. Dashboard — Kashif: Q26 out-of-state shipping and Q28 multi-state customers by region.](/docs/figures/dashboard_kashif.png)

*Figure 5. Kashif's section: Q26 and Q28 regional bar charts.*

![Figure 6. Dashboard — Waqas: Q24 top categories by shipping region and Q25 multi-unit purchase rates.](/docs/figures/dashboard_waqas.png)

*Figure 6. Waqas's section: Q24 regional top categories (Midwest selected) and Q25 multi-unit rates.*

---

<!-- ▼ SLOT 12 · OWNER: Kashif · paste 12_conclusion.md (from your *_PART.md) below this line ▼ -->


## 8. Conclusion & Future Work

### 8.1 Answers to the project questions

- **Time.** Spending doubled from 2018 to 2021. Growth jumped in 2020 (+48.7% for January–October) and then plateaued in 2022. It came almost entirely from existing customers spending more (+78% per active customer per month) and shopping on more days within a month (repeat-day share 66–74% → 76–81%), not from new customers. December peaks every year.
- **Products.** Spending is spread across about 1,800 categories. Books and pet food lead every year, income bracket, and region. Consumables (pet food, drinks, supplements) are rebought every 2–5 months, groceries are bought in multiples, and the pandemic visibly shifted spending toward home-office and health goods.
- **Customers.** Spending rises with income (2.6× from the lowest to the highest bracket) and is concentrated: the top 10% of customers produce 36% of spend. Self-reported order frequency matches real behavior. Customers who lost a job in 2021 were more likely to cut 2022 spending by half (25% vs. 17%).
- **Geography.** The South accounts for 35% of shipped spend. 7–11% of shipments go outside the customer's current state, and over half of customers ship to two or more states; customers who moved show the strongest out-of-state effect.

### 8.2 Limitations, risks, and biases

1. **Sample bias.** The participants are 5,027 volunteers who chose to share their data; they are not a random sample of Amazon shoppers or of the U.S. population. Totals describe this panel, not Amazon as a whole.
2. **Survey timing.** Demographics and state of residence were reported once, at survey time, but are applied to purchases going back to 2018 (Q14 shows the effect for movers). Survey answers are self-reported.
3. **Censoring and survivorship.** Histories start in January 2018 (Q22), and participants were recruited as active users, which inflates retention (Q19).
4. **Missing product metadata.** 6.7% of products have no category; their spend (5.4% of the window) is excluded from category rankings. Categories are Amazon's fine-grained product types, so similar items can be split across labels.
5. **Spend definition.** Spend is `unit_price × quantity`; returns, discounts, taxes, and shipping costs are not in the data.
6. **Correlation, not causation.** Life-event comparisons (Q14, Q16, Q27) show associations only; we ran no statistical significance tests.

### 8.3 Next steps

1. Map the ~1,800 product types to a smaller category hierarchy (a new lookup table) so that category analysis is less fragmented.
2. Add indexes for the heaviest query shapes — for example `(response_id, order_date)` for per-customer CTEs and `(asin, order_date)` for repurchase analysis — and measure each with `EXPLAIN ANALYZE`, or precompute monthly summary tables during loading.
3. Weight results to Census demographics and add significance tests (e.g., chi-square for movers vs. non-movers) before drawing population-level conclusions.
4. Add dashboard filters (date range, demographics) through parameterized queries, and connect with a least-privilege, read-only MySQL user.
5. Make the loading scripts idempotent, so that a rebuild does not require dropping the database by hand.


<!-- ▲ END SLOT 12 ▲ -->

---

## 9. References & AI Use Acknowledgement

### 9.1 References (APA 7)

Berke, A., Calacci, D., Mahari, R., Yabe, T., Larson, K., & Pentland, S. (2023). *Open e-commerce 1.0: Five years of crowdsourced U.S. Amazon purchase histories with user demographics* (Version 1.0) [Data set]. Harvard Dataverse. https://doi.org/10.7910/DVN/YGLYDY

Berke, A., Calacci, D., Mahari, R., Yabe, T., Larson, K., & Pentland, S. (2024). Open e-commerce 1.0, five years of crowdsourced U.S. Amazon purchase histories with user demographics. *Scientific Data, 11*(1), Article 491. https://doi.org/10.1038/s41597-024-03329-6

Group 3. (2026). *data201-group3-project* [Source code]. GitHub. https://github.com/Manomaysubban-Narasimha/data201-group3-project

JGraph. (n.d.). *draw.io (diagrams.net)* [Computer software]. https://www.drawio.com

Liu, G. (2026). *DATA 201: Database technologies for data intelligence applications* [Lecture slides, Lectures 1–14]. Department of Applied Data Science, San José State University.

Mermaid. (2024). *Mermaid* (Version 10.9.1) [Computer software]. https://mermaid.js.org

Oracle. (n.d.). *MySQL 8.0 reference manual*. Retrieved November 29, 2026, from https://dev.mysql.com/doc/refman/8.0/en/

PyMySQL contributors. (2026). *PyMySQL* (Version 1.2.4) [Computer software]. https://github.com/PyMySQL/PyMySQL

Streamlit. (2026). *Streamlit* (Version 1.67.0) [Computer software]. https://github.com/streamlit/streamlit

The pandas development team. (2026). *pandas* (Version 2.3.3) [Computer software]. https://pandas.pydata.org

U.S. Census Bureau. (n.d.). *ANSI codes for states* [Data set]. Retrieved from https://www.census.gov/library/reference/code-lists/ansi/ansi-codes-for-states.html

U.S. Census Bureau. (2023). *Vintage 2023 national and state population estimates* [Data set]. https://www.census.gov/newsroom/press-kits/2023/national-state-population-estimates.html

VanderPlas, J., Granger, B., Heer, J., Moritz, D., Wongsuphasawat, K., Satyanarayan, A., Lees, E., Timofeev, I., Welsh, B., & Sievert, S. (2018). Altair: Interactive statistical visualizations for Python. *Journal of Open Source Software, 3*(32), Article 1057. https://doi.org/10.21105/joss.01057

---

<!-- ▼ SLOT 14 · OWNER: Mourya · paste 14_ai_acknowledgement.md (from your *_PART.md) below this line ▼ -->

### 9.2 AI Use Acknowledgement

As the course policy allows, our group discussed and agreed on how to use generative AI in this project. We used it as a helper alongside the lectures, the MySQL documentation and our own testing. Every member reviewed the work submitted under their name and can explain it.

**Tool.** Claude (Anthropic), through the Claude Code extension in Visual Studio Code and the Claude chat app.

**How we used it.**

- **Understanding the dataset.** We asked questions about the survey columns and the purchase file while planning the schema and the cleaning steps.
- **Planning and debugging queries.** We used it to brainstorm what kinds of questions and query types (joins, CTEs, window functions, views) fit the project requirements, to get hints when a query failed or returned unexpected results, and to check our shared queries before pushing them.
- **Dashboard troubleshooting.** It helped find why one dashboard section failed and make that section independent of the others (commit `5ef1558`).
- **Report drafting and formatting.** It helped turn our SQL scripts, query results and notes into a first draft of this report and its figures, and split the draft into one part per member. Each member then reviewed and edited their own sections.



---

<!-- ▼ SLOT 15 · OWNER: Kashif · paste 15_appendix.md (from your *_PART.md) below this line ▼ -->


## 10. Appendix

### Appendix A. Collaboration and project-management evidence

The team used a **GitHub repository** as its project-management tool for code, SQL scripts, documentation, and version history, with feature branches (`advanced_queries`, `feature/visualizations`) merged into `main`.

| Member | Commits (through Nov 27, 2026) | Main contributions |
| --- | ---: | --- |
| Manomay Subban Narasimha | 45 (incl. 2 as `Manomaysubban-Narasimha`) | Repository and README/setup guide; ER diagram file; State/Customer DDL; Census staging, cleaning and product loading; Q09–Q12, Q17–Q19; dashboard framework (`app.py`, `db.py`) and section; pre-index baseline |
| Waqas Ahmed | 17 | Initial design and ER diagram updates; staging schema, survey loading, cleaning/loading updates; Q05–Q08, Q23–Q25; index script finalization; dashboard section |
| Mohammed Kashif Ahmed | 14 | Staging schema and loading, data cleaning, `purchase_line` loading; Q13–Q16, Q26–Q28; post-index measurements; dashboard section |
| Mourya Arnepalli | 10 | Census region/division schema, ER diagram fixes; SQL scripts part 1 and script naming; study-window definition; Q01–Q04, Q20–Q22; index creation; dashboard section |
| **Total** | **86** | Commits per month: September 3 · October 53 · November 30 |

#### A.1 Report Revision History

The following screenshots demonstrate the collaborative writing process, including individual edits, commit messages, authors, and revision dates.

**Source:** [REPORT.md Commit History](https://github.com/Manomaysubban-Narasimha/data201-group3-project/commits/main/docs/REPORT.md)

![Report revision history - Part 1](figures/appendix_a1_report_history_part1.png)

*Figure A.1.1. Report revision history (Part 1).*

![Report revision history - Part 2](figures/appendix_a1_report_history_part2.png)

*Figure A.1.2. Report revision history (Part 2).*

#### A.2 Individual Contributions

The following screenshot shows the individual contribution statistics of the team members throughout the project.

**Source:** [GitHub Contributor Statistics](https://github.com/Manomaysubban-Narasimha/data201-group3-project/graphs/contributors)

![GitHub contributor statistics](figures/appendix_a2_contributors.png)

*Figure A.2. GitHub contributor statistics.*

#### A.3 Project Version History

The following screenshots document the project's development and revision timeline, including individual contributions to the database schema, SQL queries, dashboard, and documentation.

**Source:** [Complete GitHub Commit History](https://github.com/Manomaysubban-Narasimha/data201-group3-project/commits/main/)

![Project version history - Part 1](figures/appendix_a3_project_history_part1.png)

*Figure A.3.1. Project version history (Part 1).*

![Project version history - Part 2](figures/appendix_a3_project_history_part2.png)

*Figure A.3.2. Project version history (Part 2).*

![Project version history - Part 3](figures/appendix_a3_project_history_part3.png)

*Figure A.3.3. Project version history (Part 3).*

![Project version history - Part 4](figures/appendix_a3_project_history_part4.png)

*Figure A.3.4. Project version history (Part 4).*

![Project version history - Part 5](figures/appendix_a3_project_history_part5.png)

*Figure A.3.5. Project version history (Part 5).*


### Appendix B. Full results for long queries

**Q20 — month-over-month change, all 48 months (2018–2021)**

| `order_year` | `order_month` | `active_customers` | `monthly_spend_usd` | `prior_month_spend_usd` | `month_over_month_change_pct` |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 2018 | 1 | 2,630 | 430,849.02 | NULL | NULL |
| 2018 | 2 | 2,457 | 380,464.81 | 430,849.02 | -11.7 |
| 2018 | 3 | 2,527 | 410,311.37 | 380,464.81 | 7.8 |
| 2018 | 4 | 2,470 | 376,486.13 | 410,311.37 | -8.2 |
| 2018 | 5 | 2,539 | 412,536.56 | 376,486.13 | 9.6 |
| 2018 | 6 | 2,571 | 402,416.64 | 412,536.56 | -2.5 |
| 2018 | 7 | 2,619 | 514,674.51 | 402,416.64 | 27.9 |
| 2018 | 8 | 2,671 | 457,514.65 | 514,674.51 | -11.1 |
| 2018 | 9 | 2,641 | 407,075.12 | 457,514.65 | -11.0 |
| 2018 | 10 | 2,645 | 416,860.56 | 407,075.12 | 2.4 |
| 2018 | 11 | 2,904 | 594,591.19 | 416,860.56 | 42.6 |
| 2018 | 12 | 3,232 | 697,228.62 | 594,591.19 | 17.3 |
| 2019 | 1 | 2,892 | 450,160.10 | 697,228.62 | -35.4 |
| 2019 | 2 | 2,709 | 429,843.14 | 450,160.10 | -4.5 |
| 2019 | 3 | 2,828 | 451,119.65 | 429,843.14 | 4.9 |
| 2019 | 4 | 2,735 | 444,324.76 | 451,119.65 | -1.5 |
| 2019 | 5 | 2,823 | 479,971.90 | 444,324.76 | 8.0 |
| 2019 | 6 | 2,897 | 489,477.19 | 479,971.90 | 2.0 |
| 2019 | 7 | 2,981 | 624,010.64 | 489,477.19 | 27.5 |
| 2019 | 8 | 2,928 | 501,957.82 | 624,010.64 | -19.6 |
| 2019 | 9 | 2,950 | 484,104.58 | 501,957.82 | -3.6 |
| 2019 | 10 | 2,975 | 520,794.38 | 484,104.58 | 7.6 |
| 2019 | 11 | 3,045 | 681,647.21 | 520,794.38 | 30.9 |
| 2019 | 12 | 3,439 | 874,459.92 | 681,647.21 | 28.3 |
| 2020 | 1 | 3,172 | 560,141.70 | 874,459.92 | -35.9 |
| 2020 | 2 | 3,030 | 522,123.22 | 560,141.70 | -6.8 |
| 2020 | 3 | 3,087 | 615,020.50 | 522,123.22 | 17.8 |
| 2020 | 4 | 3,225 | 724,711.43 | 615,020.50 | 17.8 |
| 2020 | 5 | 3,468 | 813,208.88 | 724,711.43 | 12.2 |
| 2020 | 6 | 3,391 | 794,324.44 | 813,208.88 | -2.3 |
| 2020 | 7 | 3,418 | 796,932.89 | 794,324.44 | 0.3 |
| 2020 | 8 | 3,428 | 788,301.77 | 796,932.89 | -1.1 |
| 2020 | 9 | 3,355 | 733,046.13 | 788,301.77 | -7.0 |
| 2020 | 10 | 3,503 | 900,448.39 | 733,046.13 | 22.8 |
| 2020 | 11 | 3,560 | 976,133.49 | 900,448.39 | 8.4 |
| 2020 | 12 | 3,819 | 1,108,722.54 | 976,133.49 | 13.6 |
| 2021 | 1 | 3,642 | 856,882.11 | 1,108,722.54 | -22.7 |
| 2021 | 2 | 3,495 | 764,713.11 | 856,882.11 | -10.8 |
| 2021 | 3 | 3,694 | 1,079,151.14 | 764,713.11 | 41.1 |
| 2021 | 4 | 3,652 | 935,401.73 | 1,079,151.14 | -13.3 |
| 2021 | 5 | 3,637 | 902,286.74 | 935,401.73 | -3.5 |
| 2021 | 6 | 3,688 | 1,044,687.92 | 902,286.74 | 15.8 |
| 2021 | 7 | 3,571 | 794,278.81 | 1,044,687.92 | -24.0 |
| 2021 | 8 | 3,661 | 874,343.88 | 794,278.81 | 10.1 |
| 2021 | 9 | 3,531 | 779,290.68 | 874,343.88 | -10.9 |
| 2021 | 10 | 3,616 | 843,115.65 | 779,290.68 | 8.2 |
| 2021 | 11 | 3,739 | 1,100,930.80 | 843,115.65 | 30.6 |
| 2021 | 12 | 3,928 | 1,139,915.07 | 1,100,930.80 | 3.5 |

**Q21 — repeat-day customers, all 48 months (2018–2021)**

| `order_year` | `order_month` | `active_customers` | `repeat_day_customers` | `repeat_day_customers_pct` | `comparison_to_study_monthly_average` | `rank_within_year` |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 2018 | 12 | 3,232 | 2,388 | 73.9 | Above typical month | 1 |
| 2018 | 7 | 2,619 | 1,849 | 70.6 | At or below typical month | 2 |
| 2018 | 11 | 2,904 | 2,050 | 70.6 | At or below typical month | 3 |
| 2018 | 8 | 2,671 | 1,832 | 68.6 | At or below typical month | 4 |
| 2018 | 3 | 2,527 | 1,714 | 67.8 | At or below typical month | 5 |
| 2018 | 1 | 2,630 | 1,765 | 67.1 | At or below typical month | 6 |
| 2018 | 4 | 2,470 | 1,656 | 67.0 | At or below typical month | 7 |
| 2018 | 9 | 2,641 | 1,767 | 66.9 | At or below typical month | 8 |
| 2018 | 10 | 2,645 | 1,767 | 66.8 | At or below typical month | 9 |
| 2018 | 6 | 2,571 | 1,714 | 66.7 | At or below typical month | 10 |
| 2018 | 5 | 2,539 | 1,692 | 66.6 | At or below typical month | 11 |
| 2018 | 2 | 2,457 | 1,630 | 66.3 | At or below typical month | 12 |
| 2019 | 12 | 3,439 | 2,660 | 77.3 | Above typical month | 1 |
| 2019 | 11 | 3,045 | 2,210 | 72.6 | At or below typical month | 2 |
| 2019 | 7 | 2,981 | 2,153 | 72.2 | At or below typical month | 3 |
| 2019 | 8 | 2,928 | 2,108 | 72.0 | At or below typical month | 4 |
| 2019 | 10 | 2,975 | 2,111 | 71.0 | At or below typical month | 5 |
| 2019 | 9 | 2,950 | 2,054 | 69.6 | At or below typical month | 6 |
| 2019 | 6 | 2,897 | 2,011 | 69.4 | At or below typical month | 7 |
| 2019 | 5 | 2,823 | 1,942 | 68.8 | At or below typical month | 8 |
| 2019 | 1 | 2,892 | 1,986 | 68.7 | At or below typical month | 9 |
| 2019 | 4 | 2,735 | 1,856 | 67.9 | At or below typical month | 10 |
| 2019 | 3 | 2,828 | 1,916 | 67.8 | At or below typical month | 11 |
| 2019 | 2 | 2,709 | 1,781 | 65.7 | At or below typical month | 12 |
| 2020 | 12 | 3,819 | 3,075 | 80.5 | Above typical month | 1 |
| 2020 | 11 | 3,560 | 2,779 | 78.1 | Above typical month | 2 |
| 2020 | 7 | 3,418 | 2,645 | 77.4 | Above typical month | 3 |
| 2020 | 10 | 3,503 | 2,685 | 76.6 | Above typical month | 4 |
| 2020 | 8 | 3,428 | 2,618 | 76.4 | Above typical month | 5 |
| 2020 | 5 | 3,468 | 2,644 | 76.2 | Above typical month | 6 |
| 2020 | 9 | 3,355 | 2,545 | 75.9 | Above typical month | 7 |
| 2020 | 6 | 3,391 | 2,572 | 75.8 | Above typical month | 8 |
| 2020 | 4 | 3,225 | 2,415 | 74.9 | Above typical month | 9 |
| 2020 | 3 | 3,087 | 2,248 | 72.8 | At or below typical month | 10 |
| 2020 | 2 | 3,030 | 2,176 | 71.8 | At or below typical month | 11 |
| 2020 | 1 | 3,172 | 2,270 | 71.6 | At or below typical month | 12 |
| 2021 | 12 | 3,928 | 3,176 | 80.9 | Above typical month | 1 |
| 2021 | 1 | 3,642 | 2,877 | 79.0 | Above typical month | 2 |
| 2021 | 3 | 3,694 | 2,896 | 78.4 | Above typical month | 3 |
| 2021 | 6 | 3,688 | 2,882 | 78.1 | Above typical month | 4 |
| 2021 | 5 | 3,637 | 2,840 | 78.1 | Above typical month | 5 |
| 2021 | 11 | 3,739 | 2,906 | 77.7 | Above typical month | 6 |
| 2021 | 4 | 3,652 | 2,838 | 77.7 | Above typical month | 7 |
| 2021 | 7 | 3,571 | 2,765 | 77.4 | Above typical month | 8 |
| 2021 | 10 | 3,616 | 2,794 | 77.3 | Above typical month | 9 |
| 2021 | 9 | 3,531 | 2,710 | 76.7 | Above typical month | 10 |
| 2021 | 8 | 3,661 | 2,788 | 76.2 | Above typical month | 11 |
| 2021 | 2 | 3,495 | 2,653 | 75.9 | Above typical month | 12 |

**Q22 — first-observed customers' share of monthly spend, all 58 months (Jan 2018 – Oct 2022)**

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
| 2019 | 2 | 2,709 | 30 | 2,679 | 1,985.09 | 427,858.05 | 429,843.14 | 0.5 |
| 2019 | 3 | 2,828 | 31 | 2,797 | 1,833.43 | 449,286.22 | 451,119.65 | 0.4 |
| 2019 | 4 | 2,735 | 28 | 2,707 | 1,726.56 | 442,598.20 | 444,324.76 | 0.4 |
| 2019 | 5 | 2,823 | 33 | 2,790 | 2,131.83 | 477,840.07 | 479,971.90 | 0.4 |
| 2019 | 6 | 2,897 | 30 | 2,867 | 2,990.82 | 486,486.37 | 489,477.19 | 0.6 |
| 2019 | 7 | 2,981 | 29 | 2,952 | 2,679.94 | 621,330.70 | 624,010.64 | 0.4 |
| 2019 | 8 | 2,928 | 23 | 2,905 | 2,139.36 | 499,818.46 | 501,957.82 | 0.4 |
| 2019 | 9 | 2,950 | 29 | 2,921 | 2,544.45 | 481,560.13 | 484,104.58 | 0.5 |
| 2019 | 10 | 2,975 | 31 | 2,944 | 1,938.76 | 518,855.62 | 520,794.38 | 0.4 |
| 2019 | 11 | 3,045 | 37 | 3,008 | 3,964.06 | 677,683.15 | 681,647.21 | 0.6 |
| 2019 | 12 | 3,439 | 51 | 3,388 | 5,376.32 | 869,083.60 | 874,459.92 | 0.6 |
| 2020 | 1 | 3,172 | 21 | 3,151 | 1,954.70 | 558,187.00 | 560,141.70 | 0.3 |
| 2020 | 2 | 3,030 | 28 | 3,002 | 3,242.99 | 518,880.23 | 522,123.22 | 0.6 |
| 2020 | 3 | 3,087 | 10 | 3,077 | 590.97 | 614,429.53 | 615,020.50 | 0.1 |
| 2020 | 4 | 3,225 | 18 | 3,207 | 2,203.52 | 722,507.91 | 724,711.43 | 0.3 |
| 2020 | 5 | 3,468 | 25 | 3,443 | 2,169.87 | 811,039.01 | 813,208.88 | 0.3 |
| 2020 | 6 | 3,391 | 25 | 3,366 | 2,836.62 | 791,487.82 | 794,324.44 | 0.4 |
| 2020 | 7 | 3,418 | 19 | 3,399 | 2,499.52 | 794,433.37 | 796,932.89 | 0.3 |
| 2020 | 8 | 3,428 | 15 | 3,413 | 1,250.18 | 787,051.59 | 788,301.77 | 0.2 |
| 2020 | 9 | 3,355 | 12 | 3,343 | 607.23 | 732,438.90 | 733,046.13 | 0.1 |
| 2020 | 10 | 3,503 | 19 | 3,484 | 653.48 | 899,794.91 | 900,448.39 | 0.1 |
| 2020 | 11 | 3,560 | 8 | 3,552 | 1,297.79 | 974,835.70 | 976,133.49 | 0.1 |
| 2020 | 12 | 3,819 | 13 | 3,806 | 867.57 | 1,107,854.97 | 1,108,722.54 | 0.1 |
| 2021 | 1 | 3,642 | 14 | 3,628 | 1,420.94 | 855,461.17 | 856,882.11 | 0.2 |
| 2021 | 2 | 3,495 | 7 | 3,488 | 677.90 | 764,035.21 | 764,713.11 | 0.1 |
| 2021 | 3 | 3,694 | 12 | 3,682 | 1,155.68 | 1,077,995.46 | 1,079,151.14 | 0.1 |
| 2021 | 4 | 3,652 | 7 | 3,645 | 366.66 | 935,035.07 | 935,401.73 | 0.0 |
| 2021 | 5 | 3,637 | 6 | 3,631 | 731.30 | 901,555.44 | 902,286.74 | 0.1 |
| 2021 | 6 | 3,688 | 4 | 3,684 | 351.90 | 1,044,336.02 | 1,044,687.92 | 0.0 |
| 2021 | 7 | 3,571 | 5 | 3,566 | 311.93 | 793,966.88 | 794,278.81 | 0.0 |
| 2021 | 8 | 3,661 | 12 | 3,649 | 1,387.74 | 872,956.14 | 874,343.88 | 0.2 |
| 2021 | 9 | 3,531 | 7 | 3,524 | 764.83 | 778,525.85 | 779,290.68 | 0.1 |
| 2021 | 10 | 3,616 | 11 | 3,605 | 1,763.28 | 841,352.37 | 843,115.65 | 0.2 |
| 2021 | 11 | 3,739 | 11 | 3,728 | 1,323.67 | 1,099,607.13 | 1,100,930.80 | 0.1 |
| 2021 | 12 | 3,928 | 13 | 3,915 | 1,233.43 | 1,138,681.64 | 1,139,915.07 | 0.1 |
| 2022 | 1 | 3,719 | 7 | 3,712 | 994.04 | 836,698.82 | 837,692.86 | 0.1 |
| 2022 | 2 | 3,562 | 0 | 3,562 | 0.00 | 761,951.75 | 761,951.75 | 0.0 |
| 2022 | 3 | 3,629 | 3 | 3,626 | 707.72 | 864,240.42 | 864,948.14 | 0.1 |
| 2022 | 4 | 3,616 | 3 | 3,613 | 83.05 | 844,323.83 | 844,406.88 | 0.0 |
| 2022 | 5 | 3,680 | 3 | 3,677 | 103.68 | 861,592.40 | 861,696.08 | 0.0 |
| 2022 | 6 | 3,628 | 1 | 3,627 | 15.97 | 920,489.23 | 920,505.20 | 0.0 |
| 2022 | 7 | 3,696 | 2 | 3,694 | 931.34 | 1,107,984.34 | 1,108,915.68 | 0.1 |
| 2022 | 8 | 3,690 | 2 | 3,688 | 215.70 | 913,526.45 | 913,742.15 | 0.0 |
| 2022 | 9 | 3,658 | 3 | 3,655 | 83.54 | 807,708.54 | 807,792.08 | 0.0 |
| 2022 | 10 | 3,726 | 1 | 3,725 | 209.93 | 935,583.65 | 935,793.58 | 0.0 |

### Appendix C. Reproducibility map

| Rubric item | File in the repository |
| --- | --- |
| `schema.sql` | `SqlScripts/04_schema_normalized.sql` (final schema), `SqlScripts/01_schema_staging.sql` (staging) |
| `load/seed.sql` | `SqlScripts/02_dataloading_staging.sql`, `SqlScripts/03_datacleaning_staging.sql`, `SqlScripts/05_dataloading_normalized.sql` |
| Saved queries and views | `SqlScripts/06_analytical_queries.sql` (28 queries, 4 views) |
| `indexes.sql` | `SqlScripts/indexes.sql` |
| ERD | `ER Diagram.drawio.xml`; Figures 1–2 in `docs/figures/` |
| README run steps | `README.md`, Steps 1–8 (install → load → validate → index → queries → dashboard) |
| Dashboard | `dashboard/app.py`, `dashboard/<Member>/dashboard.py`, `dashboard/requirements.txt` |


<!-- ▲ END SLOT 15 ▲ -->
