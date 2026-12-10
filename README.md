# Credit Card Financial Dashboard

A Power BI portfolio dashboard that turns credit-card activity and customer profiles into a clear view of revenue, usage, and customer segments.

[Transaction dashboard (PDF)](./Credit_Credit_Report%20-%20Transaction.pdf) · [Customer dashboard (PDF)](./Credit_Credit_Report%20-%20Customer.pdf)

## Business problem

The source data separates card/transaction activity from customer profiles and includes an incremental feed. This project prepares those records in MySQL and presents the combined analysis in Power BI so a stakeholder can monitor portfolio performance and identify the products, payment behaviours, and customer segments behind it.

## Tools and workflow

- **MySQL / SQL** - inspect tables, standardize transaction dates, correct a BOM-corrupted key header in the incremental files, and append new records.
- **Microsoft Power BI** - build customer and transaction report pages, KPI cards, trend and comparison visuals, and interactive filters.
- **CSV** - base credit_card and customer data plus matching incremental files.
- **Shared analysis key:** Client_Num connects card activity to customer attributes.

The repository contains 10,108 base card records and 10,108 base customer records, plus 185 incremental records for each subject. The incremental card records are dated 31-Dec-2023.

## Dashboard at a glance

Values below reflect the unfiltered report/data after the incremental load. The source files do not specify a currency, so monetary values are shown in their original units.

| Metric | Value |
|---|---:|
| Revenue | 56.52M |
| Transaction amount | 45.53M |
| Interest earned | 7.98M |
| Transactions | 667.2K |
| Customer income | 587.60M |
| Average customer satisfaction score | 3.19 |

Revenue reconciles to annual fees + transaction amount + interest earned.

## What the dashboard shows

### Transaction report

- Revenue, interest, transaction amount, and transaction count KPIs.
- Quarterly revenue and transaction-count comparison.
- Revenue by card category, card usage type, expenditure type, education level, and job type.
- Filters for quarter, date, gender, income group, and card category.

### Customer report

- Revenue, interest, income, and customer-satisfaction KPIs.
- Weekly revenue trend by gender.
- Customer analysis by age band, job, state, dependent count, marital status, education level, and income group.
- Filters for date, gender, card usage type, and card category.

## Example insights from the unfiltered report

- **Q4** is the leading quarter, with about **14.5M** revenue and **173.2K** transactions.
- **Blue** cards generate about **47.2M** revenue, the largest card-category contribution.
- **Swipe** is the largest card-usage type at about **36M** revenue.
- **Bills** are the largest expenditure type at about **14M** revenue.
- The customer page highlights the **40-50** age band and **Businessman** job category as leading revenue segments.

These are descriptive portfolio patterns, not evidence of causation.

## Repository structure

~~~text
.
├── CC_Database.sql                         # MySQL cleanup and incremental-load steps
├── credit_card.csv                         # Base card/transaction data
├── customer.csv                            # Base customer profile data
├── cc_add.csv                              # Incremental card/transaction data
├── cust_add.csv                            # Incremental customer data
├── Credit_Credit_Report.pbix               # Power BI report
├── Credit_Credit_Report - Transaction.pdf  # Exported transaction dashboard
└── Credit_Credit_Report - Customer.pdf     # Exported customer dashboard
~~~

## Reproduce the project

### Prerequisites

- MySQL
- Microsoft Power BI Desktop

### Steps

1. Create/select a MySQL database named cc.
2. Import the four CSV files into tables named credit_card, customer, cc_add, and cust_add.
3. Run the cleanup and integration statements in [CC_Database.sql](./CC_Database.sql):
   - converts Week_Start_Date to a MySQL DATE;
   - renames the BOM-corrupted Client_Num header in the incremental tables;
   - appends cc_add to credit_card and cust_add to customer.
4. Open Credit_Credit_Report.pbix in Power BI Desktop. If prompted, point the report to the local MySQL cc database and refresh.

> **Important:** The SQL file is not a complete loader. It assumes all four tables have already been created and populated, does not include table DDL or CSV import commands, and uses INSERT INTO ... SELECT *. Run the append statements once only; rerunning them will duplicate the incremental rows.

## Notes for maintainers

- The base card file uses Total_Trans_Vol, while the incremental file uses Total_Trans_Ct; the SQL append relies on matching column positions.
- Monetary currency, source-system provenance, and formal definitions for the Power BI age/income groups are not documented in the repository.
- The PBIX exposes report fields and visuals, but its DAX expressions are not included as editable text in this repository.

