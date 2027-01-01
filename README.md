# HR Attrition Analysis & Retention Plan

End-to-end people analytics project analyzing **1,470 employee records** from the fictional IBM HR Analytics Employee Attrition & Performance dataset. Built with **Python (Google Colab)**, **SQL (SQLite)**, and **Looker Studio** to uncover key attrition drivers, model replacement cost scenarios, and deliver an executive retention action plan.

## Quick Links
- 📊 **[Interactive Looker Studio Dashboard](https://datastudio.google.com/reporting/8fcf4fb0-b0f3-4771-bb5b-698d74062a0d)**
- 📄 **[Executive Summary Memo (PDF)](Executive_Memo_HR_Attrition.pdf)**
- 💻 **[Analysis Notebook (`HR_Attrition_Colab.ipynb`)](HR_Attrition_Colab.ipynb)**

---

## Dashboard Preview

| Executive Overview | Attrition Drivers | Retention Action Plan |
| :---: | :---: | :---: |
| ![Overview](01_attrition_overview.png) | ![Drivers](02_attrition_drivers.png) | ![Actions](03_retention_action_plan.png) |

---

## Key Findings & Action Plan
Overall attrition stands at **16.1%** (237 of 1,470 employees).

1. **New Joiners on Overtime**
   - **Finding:** 55.1% left (38 of 69) among employees with 0–1 years of tenure who work overtime, compared to 16.1% overall.
   - **Action:** Limit overtime requirements during an employee's first year to reduce early overload.
   - **Measure:** Track first-year employee attrition monthly.

2. **Sales Representatives**
   - **Finding:** 39.8% left (33 of 83)—the highest attrition rate of any role.
   - **Action:** Review compensation structures and sales targets, and conduct stay interviews with current employees.
   - **Measure:** Track Sales Representative attrition quarterly.

3. **Lowest Income Group**
   - **Finding:** 29.3% of the lowest-paid income quartile left, compared to 10.3% of the highest-paid quartile.
   - **Action:** Benchmark low-tier compensation against market rates for comparable roles and close clear pay gaps.
   - **Measure:** Track attrition rates by pay band quarterly.

---

## Replacement Cost Assumptions
*(No currency is stated in the dataset; figures are expressed in **income units**)*

| Scenario | Replacement Cost Assumption | Estimated Cost (Income Units) |
| :--- | :---: | :---: |
| **Low Case** | 25% of annual pay | 3,403,623 |
| **Mid Case** | 50% of annual pay | 6,807,246 |
| **High Case** | 100% of annual pay | 13,614,492 |

---

## Methodology
- **Data Cleaning & Feature Engineering:** Verified zero missing values and duplicates, dropped constant-value columns, and created `AttritionFlag`, `TenureBand`, `AgeBand`, `IncomeBand`, and `JobSatisfactionLabel`.
- **SQL Analysis:** Used in-memory SQLite to compute attrition rates
