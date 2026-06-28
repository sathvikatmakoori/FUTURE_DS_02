# Customer Retention & Churn Analysis

A complete, end-to-end customer churn and retention analytics project, built as if advising a real SaaS / subscription business on why customers leave and how to keep them.

> **Future Interns — Data Science & Analytics Internship, Task 2 (2026)**

![Overall Churn](charts/01_overall_churn.png)

## 📌 Project Abstract

Customer churn is one of the highest-impact problems in subscription businesses: acquiring a new customer is far more expensive than retaining one. This project analyzes a 7,043-customer telecom subscription dataset to identify *why* customers churn, *which* segments are highest-risk, and *what* a business should actually do about it — moving beyond charts into specific, prioritized recommendations.

## 🎯 Problem Statement

Subscription businesses lose recurring revenue every time a customer churns, but churn is rarely random — it clusters around specific contract structures, billing methods, service tiers, and points in the customer lifecycle. The goal of this project is to quantify those patterns and translate them into retention strategy.

## 🎯 Objectives

- Calculate overall churn and retention rates
- Identify the strongest churn drivers (contract type, payment method, internet service, support add-ons, demographics)
- Build a statistically valid retention/survival curve across the customer lifecycle
- Estimate Customer Lifetime Value (CLV) by segment
- Identify a specific, targetable high-risk customer segment
- Deliver actionable, prioritized business recommendations

## 🗂️ Repository Structure

```
.
├── data/
│   ├── telco_churn.csv                      # Raw dataset
│   ├── telco_churn_clean.csv                # Cleaned dataset (analysis-ready)
│   ├── retention_survival_curve.csv          # Kaplan-Meier survival curve data
│   ├── retention_snapshot_by_cohort.csv      # Tenure-cohort retention snapshot
│   └── clv_by_contract.csv                   # CLV estimates by contract type
├── python/
│   ├── generate_data.py                      # Dataset generation (see Data Source note)
│   ├── analysis.py                           # Core churn analysis + charts
│   └── analysis_extended.py                  # Survival curve, CLV, demographics, correlation
├── charts/                                   # All generated PNG charts (12 total)
├── excel/
│   ├── Customer_Churn_Analysis.xlsx          # Live workbook: raw data, pivot-style summary tables, KPI dashboard
│   ├── build_workbook.py                     # Script that generates the workbook
│   └── EXCEL_GUIDE.md                        # Step-by-step Excel walkthrough (PivotTables, KPIs, cohort table)
├── powerbi/
│   ├── dax_measures.txt                      # All DAX measures for the dashboard
│   └── POWERBI_GUIDE.md                      # Step-by-step Power BI dashboard build guide
├── docs/
│   ├── Customer_Retention_Churn_Analysis_Report.docx   # Full business report (insights + recommendations)
│   └── build_report.js                       # Script that generates the report
├── dashboard_screenshots/                    # (add your Power BI screenshots here once built)
└── README.md
```

## 🛠️ Tools Used

- **Python** — pandas, numpy, matplotlib, seaborn (cleaning, analysis, visualization, survival curve)
- **Excel** — PivotTable-equivalent summary tables, KPI dashboard, conditional-formatting heatmap
- **Power BI** — DAX measures + full dashboard build guide

## 📊 Key Results

| Metric | Value |
|---|---|
| Overall churn rate | 28.3% |
| Retention rate | 71.7% |
| Avg. tenure (active customers) | 34.0 months |
| Highest-risk segment churn rate | 64.2% (vs. 28.3% baseline) |
| Churn: month-to-month vs. two-year contract | 41.4% vs. 6.5% |
| CLV gap: month-to-month vs. annual contract | ~26% lower |

See the full report (`docs/Customer_Retention_Churn_Analysis_Report.docx`) for all 10 business insights and 7 prioritized recommendations.

## 🔍 Methodology Notes (read before reusing this analysis)

1. **No real signup date exists in the source dataset** — it's a single cross-sectional snapshot, not a longitudinal event log. A true calendar-based cohort retention matrix can't be reconstructed from it (and faking one by back-calculating signup date from tenure produces a misleading result, since tenure already *is* each customer's full observed survival time).
2. Instead, retention over the customer lifecycle is measured using a **Kaplan-Meier survival curve** — the statistically correct technique for this exact data shape, standard in survival analysis. See `charts/09_retention_survival_curve.png`.
3. **CLV figures are directional estimates**, not ledger values — calculated from each segment's own churn rate and average tenure-at-churn, capped at 72 months. Useful for comparing segments against each other, not as a precise revenue forecast.

## 📦 Data Source

This project is structured after the well-known **Telco Customer Churn dataset** (commonly distributed via Kaggle, e.g. `blastchar/telco-customer-churn`). The dataset used in this repository (`data/telco_churn.csv`) was **synthetically generated** to match that dataset's exact schema, category levels, and realistic churn-driving relationships (contract type, tenure, internet service, payment method, monthly charges), reproducing it with `python/generate_data.py`. If you have access to the original Kaggle file, you can substitute it directly — the column names and types match, so `analysis.py` and `analysis_extended.py` will run unmodified.

## 🚀 How to Reproduce

```bash
cd python
python generate_data.py        # generates data/telco_churn.csv
python analysis.py             # cleaning + core churn analysis + charts 1-8
python analysis_extended.py    # survival curve, CLV, demographics, correlation, charts 9-12
```

```bash
cd excel
python build_workbook.py       # generates Customer_Churn_Analysis.xlsx
```

To recreate the Word report, run `docs/build_report.js` with Node.js and the `docx` npm package installed.

## 💡 Skills Demonstrated

Customer retention & churn analysis · Cohort/survival analysis · Customer lifetime value modeling · Segmentation & risk scoring · Business-focused insight generation · Data cleaning & feature engineering · Dashboard design (Excel + Power BI) · Technical report writing

## 📬 Connect

Built as part of the [Future Interns](https://www.linkedin.com/company/future-interns/) Data Science & Analytics Internship program.
