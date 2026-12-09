# Umoja SACCO – Loan Credit Score Analysis

## Project Overview

This project analyses Umoja SACCO's loan portfolio using Microsoft Power BI to evaluate lending performance, borrower creditworthiness and credit risk.

The analysis focuses on identifying patterns associated with loan defaults, assessing portfolio health, comparing branch performance and providing actionable recommendations to strengthen credit risk management.

## Business Objectives

- Evaluate the overall size and financial health of the loan portfolio.
- Analyse the distribution of borrowers across credit score categories.
- Identify factors associated with loan defaults.
- Examine the relationship between income, employment status and creditworthiness.
- Identify high-risk members requiring closer monitoring.
- Compare lending performance and credit risk across branches.
- Provide data-driven recommendations to improve loan management.

## Tools & Technologies

- **Microsoft Power BI:** Data modelling, DAX calculations and interactive dashboards.
- **Power Query:** Data cleaning, transformation and preparation.
- **DAX:** Calculated columns, measures and KPI development.
- **Microsoft Excel:** Source data inspection and preparation.

## Data Preparation

The dataset was examined and prepared using Power Query.

Key activities included:

- Data profiling using Column Quality, Column Distribution and Column Profile.
- Identifying and handling duplicate records.
- Correcting data types and formatting inconsistencies.
- Reviewing missing and invalid values.
- Standardising text and date formats.
- Creating calculated fields for credit score bands, age groups and income bands.

Data cleaning decisions were documented to maintain consistency and reliability throughout the analysis.

## Data Modelling

A star schema was developed with the following structure:

- **Loans:** Fact table containing loan transactions and repayment information.
- **Members:** Member demographic and financial information.
- **Branches:** Branch information.
- **Date:** Calendar table supporting time-based analysis.

One-to-many relationships with single-direction filtering were used to support consistent reporting.

## Key Performance Indicators (KPIs)

The dashboard incorporates the following measures:

| KPI | Description |
|---|---|
| Total Loans | Number of loans in the portfolio. |
| Total Members | Number of unique members. |
| Total Disbursed | Total value of loans issued. |
| Total Outstanding | Remaining loan balances. |
| Average Credit Score | Average borrower credit score. |
| Default Rate | Percentage of loans in default. |
| PAR30 | Outstanding balances of loans more than 30 days past due as a percentage of total outstanding balances. |
| Average Interest Rate | Average interest charged on loans. |
| YoY Disbursement Growth | Annual change in loan disbursement. |

## Dashboard Structure

The interactive dashboard consists of four pages:

### 1. Executive Summary
Provides a high-level overview of portfolio performance through key financial and credit risk indicators.

### 2. Credit Risk Analysis
Examines credit score distributions, default patterns, loan types, collateral and interest rate trends.

### 3. Member Profile & Credit Behaviour
Explores member demographics, employment status, income categories, credit behaviour and high-risk member identification.

### 4. Branch Performance
Compares branches based on outstanding balances, default rates and Portfolio at Risk over 30 days (PAR30).

## Key Findings

- The average credit score was approximately **655.78**.
- The overall default rate was **11.50%**.
- Portfolio at Risk over 30 days (PAR30) stood at **12.21%**.
- Borrowers in the Poor credit score category recorded substantially higher default rates than those in stronger credit score categories.
- Lower-income groups and certain employment categories showed elevated default rates.
- Branch-level analysis revealed differences in repayment performance and outstanding loan exposure.

## Recommendations

Based on the analysis, the following actions are recommended:

1. Strengthen credit assessment, particularly for borrowers with lower credit scores.
2. Improve early repayment monitoring and follow-up on overdue accounts.
3. Review loan products with consistently high default rates.
4. Strengthen risk management and performance monitoring in high-risk branches.
5. Consider repayment capacity and income stability when assessing loan applications.

## Project Deliverables

- Cleaned and transformed dataset.
- Power BI star-schema data model.
- DAX measures and calculated columns.
- Interactive four-page Power BI dashboard.
- KPI definition sheet.
- Business findings and management recommendations.

## Conclusion

This project demonstrates the use of data analytics to transform raw lending data into meaningful business insights. Through data preparation, modelling, DAX and interactive visualisation, the analysis provides a clearer understanding of loan portfolio performance and credit risk.

The findings support more informed lending decisions, improved repayment monitoring and stronger portfolio management.

---

**Author:** Analyst Beeneum  
**Tools:** Power BI | Power Query | DAX | Excel  
**Project Category:** Data Analytics | Financial Analytics | Credit Risk Analysis