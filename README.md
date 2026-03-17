# Customer Retention & Churn Analysis

> **FutureInterns · Data Science & Analytics · Task 2 · 2026**

A business-focused churn analysis built on the Telco Customer Churn dataset, exploring why customers leave, which segments are most at risk, and what actions can improve retention. Delivered as an interactive Tableau dashboard with actionable recommendations for a subscription/SaaS stakeholder.

---

## Dashboard Preview

![Churn Analysis Dashboard](dashboard_preview.png)

---

## Project Overview

| Field | Details |
|---|---|
| **Task** | Customer Retention & Churn Analysis |
| **Program** | FutureInterns – Data Science & Analytics (2026) |
| **Tool** | Tableau Desktop |
| **Dataset** | Telco Customer Churn (Kaggle – blastchar) |
| **Records** | 7,043 customers · 21 variables |
| **Analyst** | Vasu · MPSTME (MBA Tech, Computer Engineering) |

---

## Dataset

**Source:** [Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

**File:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

**Key columns used:**

- `customerID` – unique identifier
- `tenure` – months as a customer
- `Contract` – month-to-month / one year / two year
- `InternetService` – DSL / Fiber optic / No
- `MonthlyCharges`, `TotalCharges`
- `PaymentMethod`
- `TechSupport`, `OnlineSecurity`, `OnlineBackup` – add-on services
- `SeniorCitizen`, `gender`, `Partner`, `Dependents`
- `Churn` – target variable (Yes / No)

---

## Dashboard Sheets

| Sheet | Description |
|---|---|
| KPI Overview | Churn rate, avg tenure, avg monthly charge, retention rate |
| Churn by Contract | Bar chart — month-to-month vs annual contracts |
| Churn by Tenure Group | Bar chart — 0–6 mo, 6–12 mo, 1–2 yr, 2+ yr buckets |
| Churn by Internet Service | Fiber optic vs DSL vs no internet |
| Customer Lifetime Distribution | Histogram of tenure distribution (bimodal pattern) |
| Segmentation Heatmap | Contract × Internet Service churn rate matrix |
| Add-on Services Impact | TechSupport × OnlineSecurity vs churn |

---

## Key Findings

- **26.5% overall churn rate** — 1,869 of 7,043 customers churned
- **Month-to-month contracts** churn at 42.7% vs 2.8% for two-year contracts — strongest single predictor
- **First 0–6 months** are the highest-risk window at 53% churn rate
- **Fiber optic + month-to-month** = highest-risk segment at 54.6% churn rate
- **Churned customers pay $9.6/month more** on average ($74.4 vs $64.8), signalling price-value mismatch
- **Electronic check users** churn at disproportionately higher rates vs auto-pay methods

---

## Strategic Recommendations

| Priority | Recommendation |
|---|---|
| High | Launch contract upgrade program — 15–20% discount to shift month-to-month to annual |
| High | 90-day onboarding retention program with Day 7 / 30 / 60 touchpoints |
| High | Bundle TechSupport + OnlineSecurity free for first 3 months on fiber plans |
| Medium | Incentivise auto-pay enrollment with a $5/month bill credit |
| Medium | Create a senior citizen support tier with simplified billing and dedicated support |

---

## Calculated Fields (Tableau)

```
// Churn Flag
IF [Churn] = "Yes" THEN 1 ELSE 0 END

// Churn Rate
SUM([Churn Flag]) / COUNT([Customer ID])

// Tenure Band (pre-processed in Excel)
=IF(B2<=6,"0-6 Months",IF(B2<=12,"6-12 Months",IF(B2<=24,"1-2 Years","2+ Years")))
```

---

## Files

```
├── WA_Fn-UseC_-Telco-Customer-Churn.csv   # Raw dataset
├── churn_analysis.twbx                    # Packaged Tableau workbook
├── dashboard_preview.png                  # Dashboard screenshot
└── README.md                              # This file
```

---

## Skills Demonstrated

- Customer retention & churn analysis
- Cohort analysis and customer segmentation
- Customer lifetime metrics
- Business-focused insight generation
- Data-driven decision making
- Tableau dashboard design

---

## About

Built as part of the **FutureInterns Data Science & Analytics internship program (2026)**.  
Dataset: [Telco Customer Churn on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
