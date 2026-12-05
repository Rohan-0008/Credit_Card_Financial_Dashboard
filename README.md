# Credit Card Financial Dashboard | MySQL + Power BI

An evidence-based credit-card portfolio analysis that turns customer and transaction records into interactive Power BI reporting. The project combines MySQL-based data preparation with two dashboard pages for transaction performance and customer segmentation.

> **Data scope:** 10,293 customer and transaction records after adding 185 incremental rows dated 31-Dec-2023. Monetary units are shown exactly as supplied in the source data; the repository does not specify a currency.

## Table of Contents

- [Project Overview](#project-overview)
- [Executive Summary](#executive-summary)
- [STAR Method](#star-method)
- [Business Questions Answered](#business-questions-answered)
- [Dataset Description](#dataset-description)
- [SQL Analysis and Technical Implementation](#sql-analysis-and-technical-implementation)
- [Power BI Dashboard Analysis](#power-bi-dashboard-analysis)
- [Key Performance Indicators](#key-performance-indicators)
- [Key Business Insights](#key-business-insights)
- [Dashboard Reports](#dashboard-reports)
- [Project Folder Structure](#project-folder-structure)
- [Challenges and Learnings](#challenges-and-learnings)
- [Interview Preparation - Quick Revision](#interview-preparation---quick-revision)
- [Future Improvements](#future-improvements)
- [Conclusion](#conclusion)

## Project Overview

| Item | Details |
|---|---|
| **Business domain** | Credit card portfolio and customer analytics |
| **Objective** | Monitor revenue, transaction activity, interest income, customer satisfaction, and segment performance |
| **Stack** | MySQL, SQL, Microsoft Power BI, Power BI calculated fields/aggregations |
| **Source files** | Two base CSV files, two incremental CSV files, one MySQL script, one PBIX report, and two exported PDF reports |
| **Reporting period** | 01-Jan-2023 to 31-Dec-2023 after the incremental load |
| **Grain** | One record per `Client_Num` in each aligned customer and transaction file |

The report is designed to help an analyst identify where portfolio revenue comes from, which customer segments are most valuable, how customers transact, and how performance moves through the year.

## Executive Summary

The project analyzes a 2023 credit-card portfolio by combining customer demographics with transaction data. MySQL is used to standardize dates, correct BOM-corrupted column names, and append incremental records; Power BI provides interactive customer and transaction views. The final model reports **56.52M** revenue, **45.53M** transaction amount, **7.98M** interest, and **667.2K** transactions. Revenue is concentrated in Blue cards, swipe transactions, customers aged 40-50, and the businessman segment. The dashboard lets a stakeholder filter these findings by reporting date, quarter, gender, income group, and card category.

## STAR Method

### Situation

A credit-card portfolio needs a concise way to track revenue, transaction behavior, interest income, and customer composition. The source files contain separate customer and transaction records plus a small set of later incremental records, while dates and one CSV header require cleanup before reliable reporting.

### Task

Build a repeatable analytical view that answers:

- What are total revenue, transaction amount, interest income, transaction count, income, and customer satisfaction?
- Which card products, payment methods, expenditure types, quarters, and customer segments contribute most revenue?
- How does revenue change through the year?
- Can the report incorporate newly received customer and transaction records?

### Action

1. **Profiled the input files.** The base `credit_card.csv` and `customer.csv` each contain 10,108 records; `cc_add.csv` and `cust_add.csv` each contribute 185 incremental records.
2. **Prepared data in MySQL.** `CC_Database.sql` creates/selects database `cc`, inspects tables with `SHOW TABLES`, previews data, and uses `DESCRIBE` to validate table structure.
3. **Standardized dates.** It converts `Week_Start_Date` with `STR_TO_DATE(..., '%d-%m-%Y')` and changes the field to the `DATE` type in both transaction tables.
4. **Corrected a source-quality issue.** It renames the BOM-corrupted `ï»¿Client_Num` header in each incremental table to `Client_Num`.
5. **Loaded incremental data.** It appends `cc_add` to `credit_card` and `cust_add` to `customer` using `INSERT INTO ... SELECT *`.
6. **Built the Power BI model/report.** The extracted report layout contains `cc credit_card` and `cc customer` tables and uses fields from both in the customer visuals. The common business key is `Client_Num`; the matching source cardinalities and cross-table visuals support this model design.
7. **Created dashboard measures/fields.** The report aggregates Revenue, Total_Trans_Amt, Total_Trans_Vol, Interest_Earned, Income, and Cust_Satisfaction_Score. A derived `Revenue` field reconciles to `Annual_Fees + Total_Trans_Amt + Interest_Earned`. The report layout also references `current_week_Revenue`, `Previous_week_Revenue`, and `wow_revenue`; their DAX formulas are stored in the PBIX binary model and are not available in the repository as text.

### Result

| Verified finding | Numerical evidence | What it means | Recommended action |
|---|---:|---|---|
| Portfolio scale | Revenue **56,517,010.81**; transaction amount **45,533,021.00**; interest **7,982,479.81** | The dashboard has a sizeable 2023 baseline across spending, interest, and fees. | Track the three components separately to distinguish spend-led growth from interest/fee growth. |
| Q4 is strongest quarter | Q4 revenue **14,496,601.63**, up **3.81%** from Q1 and **1.83%** from Q3 | Revenue finishes the year at its peak. | Investigate Q4 campaigns, seasonality, and customer cohorts; carry successful levers into the next Q1. |
| Blue cards dominate | Blue revenue **47,188,611.62** (**83.49%** of portfolio revenue) | Revenue concentration is high in one card category. | Protect Blue-card retention while testing upgrades for high-value Blue customers. |
| Swipe is the main payment behavior | Swipe revenue **35,662,565.26** (**63.10%**) vs. Chip **17,338,110.67** and Online **3,516,334.88** | The portfolio depends heavily on physical swipe transactions. | Promote chip/contactless and online usage where lower-cost or safer payment behavior is strategically preferred. |
| Bills are the largest expenditure type | Bills revenue **14,001,372.30** | Recurring/essential spend is the largest revenue-driving category. | Develop bills-linked offers, autopay incentives, or category partnerships. |
| The 40-50 age group is largest | Revenue **25,583,024.24** (**45.26%**) | Mid-career customers are the most valuable age segment in this dataset. | Prioritize tailored credit-limit, rewards, and retention journeys for this group. |
| Businessman is the top job segment | Revenue **17,697,472.01** | Customer profession is a meaningful segmentation lens. | Test business-focused benefits and spend-category offers for this segment. |

## Business Questions Answered

1. What is the portfolio's total revenue, transaction amount, interest income, transaction count, income, and satisfaction score?
2. How does revenue vary by quarter and by week?
3. Which card categories contribute the most revenue, transaction amount, and interest?
4. Which payment method - Swipe, Chip, or Online - drives the most revenue?
5. Which expenditure types generate the most revenue?
6. Which customer job, age, gender, education, marital-status, dependent-count, income-group, and state segments are most valuable?
7. How do revenue and transaction count move together by quarter?
8. Can incoming customer and transaction records be appended consistently after cleaning?
9. What week-over-week revenue indicators are surfaced in the report layout?

## Dataset Description

| Dataset / table | Rows | Important columns | Meaning and analytical purpose |
|---|---:|---|---|
| `credit_card.csv` / `credit_card` | 10,108 | `Client_Num`, `Card_Category`, `Week_Start_Date`, `Qtr`, `Total_Trans_Amt`, `Total_Trans_Vol`, `Interest_Earned`, `Annual_Fees`, `Use Chip`, `Exp Type` | Base transaction/card activity. Supplies revenue components, transaction volume, timing, card, payment, and spend-category attributes. |
| `customer.csv` / `customer` | 10,108 | `Client_Num`, `Customer_Age`, `Gender`, `Education_Level`, `Marital_Status`, `state_cd`, `Customer_Job`, `Income`, `Cust_Satisfaction_Score` | Base customer profile. Supports demographic, geographic, employment, income, and satisfaction segmentation. |
| `cc_add.csv` / `cc_add` | 185 | `Client_Num`, `Week_Start_Date`, `Total_Trans_Amt`, `Total_Trans_Ct`, `Interest_Earned` | Incremental transaction feed dated 31-Dec-2023. Its transaction-count header is `Total_Trans_Ct`; it contributes **11,583** to the dashboard's total transaction count. |
| `cust_add.csv` / `cust_add` | 185 | `Client_Num` and the same core profile fields as `customer.csv` | Incremental customer feed aligned to the later transactions. |
| `Credit_Credit_Report.pbix` | - | `cc credit_card`, `cc customer`, report pages, aggregations, calculated/report fields | Power BI source report containing the transaction and customer dashboard pages. |

### Data quality and reconciliation notes

- The base and incremental files align one-for-one on `Client_Num`, giving **10,293** unique customers and **10,293** transaction records after the append.
- Base dates span 01-Jan-2023 to 24-Dec-2023; the incremental records are dated 31-Dec-2023.
- The incremental transaction file uses `Total_Trans_Ct`, while the base file uses `Total_Trans_Vol`. Together they reconcile to **667,234** transactions, displayed as **667.2K** in Power BI.
- The revenue total reconciles to the sum of annual fees, transaction amount, and interest: **3,001,510.00 + 45,533,021.00 + 7,982,479.81 = 56,517,010.81**.

## SQL Analysis and Technical Implementation

### Implemented SQL

| Technique | Evidence in `CC_Database.sql` | Why it was used | Business value |
|---|---|---|---|
| Database selection | `CREATE DATABASE cc`, `USE cc` | Establishes the MySQL workspace. | Keeps project data isolated. |
| Data exploration | `SHOW TABLES`, `SELECT *`, `DESCRIBE` | Checks available objects, sample records, and schemas before transformation. | Reduces incorrect assumptions about source fields. |
| Date transformation | `STR_TO_DATE(Week_Start_Date, '%d-%m-%Y')` | Converts text dates into typed dates. | Enables correct date filtering and time-based visuals. |
| Data-type enforcement | `ALTER TABLE ... MODIFY COLUMN Week_Start_Date DATE` | Makes the cleaned date field consistently queryable. | Supports the dashboard's date slicer and quarter/week views. |
| Column cleanup | `RENAME COLUMN ï»¿Client_Num TO Client_Num` | Removes a BOM-induced header defect in incremental files. | Preserves the key needed to align added customer and transaction records. |
| Incremental loading | `INSERT INTO credit_card SELECT * FROM cc_add` and the customer equivalent | Appends the 185 new rows per entity. | Extends reporting through 31-Dec-2023. |

### Techniques not evidenced in the SQL script

The committed SQL script does **not** contain SQL joins, `GROUP BY` aggregations, `CASE` statements, subqueries, CTEs, window functions, or analytical date queries. Those techniques are therefore not claimed as part of the MySQL implementation. The aggregation and segmentation shown in this project occur in the Power BI report/model.

Also note that the script assumes the `credit_card`, `customer`, `cc_add`, and `cust_add` tables already exist; it does not include `CREATE TABLE` or CSV import commands.

## Power BI Dashboard Analysis

### Model and calculation notes

- The report contains two primary data tables: `cc credit_card` and `cc customer`.
- `Client_Num` is the common business key. Customer and transaction fields appear together in the report's visuals; matching counts and reconciled totals validate the aligned model.
- The report uses a calculated/derived `Revenue` field. It is verified by the source data as **Annual_Fees + Total_Trans_Amt + Interest_Earned**.
- Accessible named fields include `AgeGroup`, `IncomeGroup`, `Week_num2`, `current_week_Revenue`, `Previous_week_Revenue`, and `wow_revenue`.
- The PBIX layout exposes the measure names and visual bindings, but not the DAX formula text from its binary data model. This README intentionally does not invent DAX formulas or the thresholds behind `AgeGroup` and `IncomeGroup`.

| Dashboard page | Visualizations and KPIs | Business questions answered |
|---|---|---|
| **CC Transaction** | KPI cards for Revenue, Total Interest, Transaction Amount, and Transaction Count; quarterly revenue + transaction-count combo chart; card-category table; bar charts by expenditure type, education, job, card category, and card usage; gender/income/card slicers and `Week_Start_Date` slicer. | How much is being transacted? Which products, payment types, spend categories, quarters, and customer segments drive revenue? |
| **CC Customer** | KPI cards for Revenue, Total Interest, Income, and CSS; weekly revenue by gender; revenue by age group, dependents, marital status, education, income group, and top states; customer-job table; gender/card/usage/quarter selectors and `Week_Start_Date` slicer. | Which customers contribute most revenue and income? How does revenue change over time and across demographics? |
| **Page 1** (present in PBIX layout; no matching exported PDF) | Card-category revenue column chart; week/date transaction-amount line chart; week-over-week revenue fields; delinquency and activation tables by customer job. | This appears to be an exploratory/report-development page. Its layout was inspected, but no exported visual was supplied, so no numerical findings are claimed for it. |

### Important visual interpretations

| Visual | Verified finding | Business interpretation |
|---|---:|---|
| Quarterly revenue and transaction count | Q1 **13.96M**, Q2 **13.82M**, Q3 **14.24M**, Q4 **14.50M** revenue; transaction counts **163.3K**, **164.2K**, **166.6K**, **173.2K** | Q4 leads on both revenue and transactions. |
| Revenue by card category | Blue **47.19M**, Silver **5.66M**, Gold **2.53M**, Platinum **1.14M** | The revenue mix is strongly concentrated in Blue cards. |
| Revenue by card usage type | Swipe **35.66M**, Chip **17.34M**, Online **3.52M** | Physical swipe behavior is dominant. |
| Revenue by expenditure type | Bills **14.00M**, Entertainment **9.78M**, Fuel **9.59M**, Grocery **8.73M**, Food **8.38M**, Travel **6.04M** | Bills and recurring/essential categories merit targeted offers. |
| Revenue by customer job | Businessman **17.70M**, White-collar **10.28M**, Selfemployeed **8.54M**, Govt **8.34M** | The dashboard identifies high-value professional segments. |
| Revenue by age group | 40-50 **25.58M**, 50-60 **16.29M**, 30-40 **11.59M** | Mid-career customers account for most portfolio revenue. |
| Revenue by gender | M **30.93M**, F **25.59M** | Revenue skews moderately toward male customers in this sample. |
| Top states | TX **13.02M**, NY **12.97M**, CA **12.90M**, FL **9.97M**, NJ **4.38M** | Revenue is concentrated in five states, led narrowly by Texas. |

## Key Performance Indicators

| KPI | Definition | Actual value | Business meaning |
|---|---|---:|---|
| Revenue | Annual fees + total transaction amount + interest earned | **56,517,010.81** | Overall portfolio value represented by the report. |
| Transaction amount | Sum of `Total_Trans_Amt` | **45,533,021.00** | Customer spending volume in monetary units. |
| Interest earned | Sum of `Interest_Earned` | **7,982,479.81** | Interest-income contribution. |
| Annual fees | Sum of `Annual_Fees` | **3,001,510.00** | Fee-income contribution. |
| Transaction count | `Total_Trans_Vol` plus incremental `Total_Trans_Ct` | **667,234** | Usage/activity volume; shown as **667.2K** in the dashboard. |
| Customer income | Sum of `Income` | **587,599,783** | Context for income-group segmentation. |
| Customer satisfaction score (CSS) | Average `Cust_Satisfaction_Score` | **3.19** | Average satisfaction on the source scale. |
| Customer records | Unique `Client_Num` after incremental load | **10,293** | Covered customer population. |

## Key Business Insights

1. **Revenue totals 56.52M.** Transaction amount provides **45.53M** of the total, while interest contributes **7.98M** and annual fees **3.00M**. Keep component-level KPIs together so revenue quality is visible, not just the headline total.
2. **Q4 is the high point.** Q4 revenue reaches **14.50M**, exceeding Q1 by **532,238.86 (3.81%)**. Review Q4 offers and calendar effects before reusing them in next year's first quarter.
3. **Blue cards are the core revenue engine.** They generate **47.19M**, or **83.49%** of revenue. This concentration makes Blue-card retention important and creates a clear upgrade opportunity for eligible customers.
4. **Swipe transactions produce 35.66M.** At **63.10%** of total revenue, Swipe is far ahead of Chip and Online. The business can test digital and chip incentives if it wants a more balanced payment mix.
5. **Bills are the leading expenditure type at 14.00M.** This is **24.77%** of portfolio revenue. Bills-focused rewards or autopay partnerships are a logical hypothesis to test.
6. **Customers aged 40-50 generate 25.58M.** This group contributes **45.26%** of revenue, more than any other age band. Prioritize relevant rewards, retention, and credit-management offers for this cohort.
7. **Businessman customers lead with 17.70M.** The next segment, White-collar, generates **10.28M**. Profession-specific propositions may increase relevance while avoiding one-size-fits-all campaigns.
8. **Texas, New York, and California are tightly clustered at the top.** Their revenues are **13.02M**, **12.97M**, and **12.90M** respectively. Use geographic testing to learn which local initiatives can scale.

## Dashboard Reports

No standalone PNG/JPG dashboard screenshots are versioned in the repository. To avoid adding files outside the requested README-only change, the available exported dashboard reports are linked below.

- [Credit Card Transaction Report (PDF)](./Credit_Credit_Report%20-%20Transaction.pdf) - KPIs, quarterly revenue/activity, card-category results, payment method, expenditure type, and customer-segment analysis.
- [Credit Card Customer Report (PDF)](./Credit_Credit_Report%20-%20Customer.pdf) - KPIs, weekly trend, customer demographics, job, income, education, state, marital status, and dependent analysis.

## Project Folder Structure

```text
Credit_Card_Financial_Dashboard/
├── CC_Database.sql                         # MySQL inspection, cleanup, and incremental-load script
├── credit_card.csv                         # Base card/transaction dataset (10,108 rows)
├── customer.csv                            # Base customer dataset (10,108 rows)
├── cc_add.csv                              # Incremental card/transaction dataset (185 rows)
├── cust_add.csv                            # Incremental customer dataset (185 rows)
├── Credit_Credit_Report.pbix               # Power BI report/model
├── Credit_Credit_Report - Transaction.pdf  # Exported transaction dashboard
├── Credit_Credit_Report - Customer.pdf     # Exported customer dashboard
└── README.md                               # Project documentation
```

## Challenges and Learnings

- **Date typing matters.** Converting `Week_Start_Date` from text to `DATE` is essential for a dependable Power BI date slicer and chronological reporting.
- **Source encoding can break keys.** The BOM-corrupted `Client_Num` header would prevent consistent key handling if not renamed.
- **Incremental schemas must be checked carefully.** The incremental count field is named `Total_Trans_Ct`, while the base field is `Total_Trans_Vol`. This explains why a naïve sum of only the base-column name understates dashboard activity by **11,583** transactions.
- **Dashboard validation should be numerical, not visual only.** Revenue components, customer records, and the displayed 667.2K transaction count were reconciled against the CSV files.
- **Document only what is evidenced.** The SQL script does not contain advanced analytical SQL, and the PBIX does not expose DAX expressions as text. A strong project explanation distinguishes implemented work from reasonable next steps.

## Interview Preparation - Quick Revision

### 60-second project explanation

> I built a credit card financial dashboard using MySQL and Power BI to analyze 2023 customer and transaction activity. I started with two base CSV files and two incremental files. In MySQL, I standardized the transaction date, fixed BOM-corrupted key headers in the incremental files, and appended 185 new customer and transaction records. In Power BI, I combined customer and transaction attributes through Client_Num and built customer and transaction pages with interactive date, category, gender, and income filters. The final report shows 56.52 million in revenue, 45.53 million in transaction amount, 7.98 million in interest, and 667.2 thousand transactions. My key finding was that Blue cards, swipe usage, customers aged 40 to 50, and businessman customers drive the largest share of revenue. I would use these findings to prioritize retention, upgrade, and category-specific offer experiments.

### SQL concept revision

| Concept actually used | Project-specific example | Why it matters |
|---|---|---|
| Database context | `CREATE DATABASE cc;` and `USE cc;` | Establishes the workspace for project tables. |
| Data exploration | `SHOW TABLES;`, `SELECT * FROM credit_card;`, `DESCRIBE customer;` | Confirms what is loaded and validates field structure before cleaning. |
| Text-to-date conversion | `STR_TO_DATE(Week_Start_Date, '%d-%m-%Y')` | Converts DD-MM-YYYY strings to usable dates. |
| Schema change | `ALTER TABLE credit_card MODIFY COLUMN Week_Start_Date DATE;` | Enforces the correct type for filtering/reporting. |
| Column rename | `RENAME COLUMN ï»¿Client_Num TO Client_Num;` | Fixes an encoding-related source-header issue. |
| Incremental load | `INSERT INTO credit_card SELECT * FROM cc_add;` | Adds late-arriving records to the main table. |

**Be precise in an interview:** joins, `GROUP BY`, `CASE`, subqueries, CTEs, and window functions are valuable SQL techniques, but they are **not present in this repository's SQL script**. Do not claim to have implemented them here.

### Power BI concept revision

| Concept | Evidence in this project | How to explain it |
|---|---|---|
| Data model | `cc credit_card` and `cc customer` are report tables; `Client_Num` is the shared source key. | I used customer attributes to segment transaction-based revenue. |
| Derived field | `Revenue` reconciles to annual fees + transaction amount + interest earned. | It gives one business metric for portfolio value while retaining the components for drill-down. |
| Aggregations | Sum of Revenue, Total_Trans_Amt, Total_Trans_Vol, Interest_Earned, Income; average CSS. | KPIs and bars aggregate raw records into decision-ready measures. |
| Calculated/report fields | Layout references `AgeGroup`, `IncomeGroup`, `Week_num2`, `current_week_Revenue`, `Previous_week_Revenue`, and `wow_revenue`. | The report supports demographic grouping and time-comparison logic. Formula text was not extractable from the PBIX. |
| Filters and slicers | `Week_Start_Date`, quarter, gender, income group, card category, and usage type. | Stakeholders can focus the same model on a date range or specific segment. |
| Visual selection | KPI cards, combo chart, line chart, bars, tables, and treemaps. | Each visual answers a distinct question: magnitude, trend, ranking, composition, or detail. |

### Top 20 project-specific interview questions

1. **What problem does the dashboard solve?**  
   It gives a single view of revenue, transactions, interest, and customer segments so stakeholders can spot concentration and performance patterns.

2. **What is the reporting period?**  
   01-Jan-2023 through 31-Dec-2023 after the incremental 31-Dec load.

3. **How many records are analyzed?**  
   10,293 unique customer records and 10,293 aligned transaction records.

4. **What is the revenue definition?**  
   The verified revenue field is annual fees plus total transaction amount plus interest earned.

5. **How did you validate total revenue?**  
   I reconciled 3,001,510.00 in fees, 45,533,021.00 in transaction amount, and 7,982,479.81 in interest to 56,517,010.81 total revenue.

6. **Why convert `Week_Start_Date` to a DATE?**  
   Text dates can sort/filter incorrectly; a typed DATE supports reliable slicers and time visuals.

7. **What data-quality issue did you fix?**  
   The incremental files had a BOM-corrupted `Client_Num` header, which I renamed.

8. **How did you handle incremental data?**  
   I used `INSERT INTO ... SELECT *` to append 185 new transaction and 185 new customer records.

9. **Why is the transaction count 667.2K rather than 655.7K?**  
   The base file's `Total_Trans_Vol` totals 655,651, while the incremental file contributes 11,583 through its differently named `Total_Trans_Ct` field.

10. **Which card category is most important?**  
    Blue cards: 47.19M revenue, or 83.49% of the total.

11. **Which quarter performed best?**  
    Q4 with 14.50M revenue and about 173.2K transactions.

12. **Which payment method is dominant?**  
    Swipe, with 35.66M revenue (63.10%).

13. **What expenditure category leads?**  
    Bills at 14.00M revenue.

14. **Which age group is most valuable?**  
    Age 40-50 at 25.58M revenue.

15. **Which job segment is largest?**  
    Businessman at 17.70M revenue.

16. **What does CSS represent?**  
    It is the dashboard's customer-satisfaction KPI; its average source value is 3.19.

17. **How does Power BI combine the two subjects?**  
    Transaction measures are sliced by customer attributes through the shared `Client_Num` key; the report layout demonstrates cross-table visual bindings.

18. **Which DAX did you write?**  
    The PBIX exposes measure names for current-week, previous-week, and week-over-week revenue, but not their formulas in the repository. I would not present unverified formula text as authored DAX.

19. **Did the MySQL script use CTEs or window functions?**  
    No. It focuses on inspection, cleaning, type conversion, renaming, and incremental loading.

20. **What would you do first with these insights?**  
    Run controlled retention/upgrade and category-offer tests for Blue-card, swipe-heavy, 40-50, and businessman cohorts, measuring incremental revenue and satisfaction.

### Top 5 challenging follow-up questions

1. **How would you prevent a duplicate incremental load?**  
   Add a primary/unique key strategy and load into staging first; compare incoming `Client_Num`/date keys before merging.

2. **Why is `INSERT ... SELECT *` risky in production?**  
   It relies on positional column order and matching schemas. Explicit column lists and validation checks are safer, especially because the incremental count field has a different name.

3. **How would you prove the relationship cardinality in Power BI?**  
   Inspect Model view or metadata, check uniqueness of `Client_Num` in each table, and validate that adding a customer field does not duplicate transaction totals.

4. **How would you test whether Q4 growth is meaningful?**  
   Compare Q4 to prior quarters by cohort, expenditure type, and payment method; then control for seasonality and changes in customer count.

5. **What is missing before using this as a production portfolio dashboard?**  
   A documented refresh pipeline, explicit table DDL/import process, data-quality tests, currency/business definitions, access controls, and monitored incremental upserts.

### Resume bullet points

- Built a MySQL and Power BI credit-card analytics dashboard across **10,293** customers and transactions, delivering KPI visibility for **56.52M** revenue, **45.53M** transaction amount, and **667.2K** transactions.
- Standardized date fields, resolved BOM-corrupted key headers, and integrated **185** incremental customer and transaction records to extend the reporting period through 31-Dec-2023.
- Developed interactive customer and transaction dashboards that exposed revenue concentration in Blue cards (**83.49%** of revenue), Swipe usage (**63.10%**), and the 40-50 age segment (**25.58M**).
- Reconciled dashboard totals to source-level revenue components and identified Q4 as the strongest quarter at **14.50M** revenue.

## Future Improvements

1. Add `CREATE TABLE` DDL, explicit CSV-load commands, data types, primary keys, and foreign keys so the MySQL pipeline is reproducible end-to-end.
2. Replace `SELECT *` in incremental loads with explicit columns and a staging/upsert pattern that rejects duplicates and schema drift.
3. Store the transaction-count field under a consistent canonical name across base and incremental feeds.
4. Publish documented DAX expressions and a data dictionary for Revenue, CSS, age groups, income groups, and week-over-week logic.
5. Add a dedicated date table and clearly defined fiscal/calendar logic for richer time intelligence.
6. Add refresh monitoring, row-count reconciliations, null/duplicate tests, and threshold-based alerts.
7. Include delinquency, activation, credit utilization, and acquisition-cost analysis with documented business definitions.
8. Evaluate campaign/offer performance with controlled experiments instead of assuming segment correlations are causal.

## Conclusion

This project demonstrates an end-to-end analytics workflow: inspect and clean source files in MySQL, append incremental data, validate KPIs against raw records, and communicate results in Power BI. The verified outcome is a focused view of a **56.52M** portfolio, revealing where revenue, customer value, and payment behavior are concentrated while documenting the technical limits and next steps needed for production use.
