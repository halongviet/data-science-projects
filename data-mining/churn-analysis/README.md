# Telco Customer Churn Analysis

Group of 3 · Kim Nguyen, Viet Ha, Eric Zhao

## Problem

A telecom provider is losing a quarter of its customers. The business needs to know which
customers leave, what that costs, and which lever to pull first.

## Approach

Preprocessing (missing values, dtypes, categorical encoding, feature engineering) → exploratory
analysis → Random Forest with feature selection and cross-validation.

## Results

Accuracy 0.766 · Precision 0.551 · Recall 0.634 · F1 0.590

The business finding mattered more than the classifier. Churned customers are **26.5%** of the
base but **17.8%** of revenue, concentrated in month-to-month contracts. Targeting the **800
customers who carry 80% of that segment's revenue** protects an estimated **17% of customer
lifetime value** — a far shorter action list than "everyone at risk". The recommended discount is
capped below the 14% revenue-churn rate, so the fix cannot cost more than the churn it prevents.

## Attribution

My section was **"Understand Telco's Customers & Services"**: the demographic profile, the
subscription and service mix, and the churn impact on customer base and revenue — the 26.5% /
17.8% sizing the rest of the strategy is built on.

The notebook here is my own end-to-end analysis, carried further than my section required.
The team's report and slides are a joint deliverable and are not published here.

## Data

Telco customer churn dataset (IBM sample data). Not included.
