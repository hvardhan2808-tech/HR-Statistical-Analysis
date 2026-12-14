# HR Statistical Analysis & Trend Identification (Week 2)

Descriptive and inferential statistical analysis conducted on 3,000 validated Human Resources records using **Microsoft Excel** and **Python (SciPy)**.

## Repository Contents
* **`HR_Statistical_Analysis.xlsx`** — Multi-tab Excel analysis workbook (`HR_clean_dataset`, `Validation_Summary`, `Descriptive_Stats`, `Visualizations`, `Inferential_Tests`).
* **`HR_Statistical_Analysis_Report.docx`** — Formal statistical report covering methodology, visualizations, hypothesis test outcomes, and HR recommendations.

## Key Statistical Findings (α = 0.05)
* **Critical Early-Tenure Attrition Window (One-Way ANOVA: F = 193.83, p < 0.0001):** Retained employees average **2.47 years** of tenure (median `2.46 yrs`), whereas voluntary resignations (`1.32 yrs`) and involuntary separations (`1.37 yrs`) cluster around **12–16 months**.
* **Department Turnover Disparities (Chi-Square: χ² = 12.20, df = 5, p = 0.0321):** Separation rates vary significantly across departments, led by **Executive Office (79.17%)** and **Admin Offices (60.00%)** against the **51.10%** organizational baseline.
* **Survey & Rating Independence (Pearson |r| ≤ 0.03, Welch's t-Test p > 0.14):** Performance ratings, engagement, satisfaction, and training cost operate independently, highlighting a schema decoupling anomaly (`ANOVA F = 0.31, p = 0.8194`) between numeric ratings and categorical performance labels.
