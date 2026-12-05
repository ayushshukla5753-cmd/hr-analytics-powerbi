# HR Analytics Dashboard (Power BI)

An interactive Power BI dashboard that analyzes employee attrition, to help HR teams understand which groups of employees are leaving most.

## 📌 Problem Statement
The company's attrition rate is **16.1%**, above the target of **10% or less**. This dashboard breaks attrition down by department, job role, age group, gender and tenure so HR can see where to focus.

## 📂 Dataset
- **Source:** IBM HR Analytics Employee Attrition dataset (Kaggle)
- **Size:** 1,470 employees
- **Key fields:** Department, Job Role, Age, Gender, Education, Years at Company, Attrition
- **File:** `data/HR_Analytics.csv`

## 🛠️ Tools Used
- Power BI (dashboard, DAX measures, KPI cards and charts)

## 📊 Key Metrics
| Metric | Value |
|---|---|
| Total employees | 1,470 |
| Employees who left | 237 |
| Active employees | 1,233 |
| Attrition rate | 16.1% |
| Target attrition | ≤ 10% |
| Average age | 37 years |

## 🖼️ Dashboard Preview

### Full Dashboard
![Dashboard](images/dashboard.png)

### KPIs
![KPIs](images/KPIs.png)

### Charts
![Charts](images/Charts.png)

## 🔍 Key Insights
- **Attrition is above target:** at 16.1% (237 of 1,470 employees), attrition is above the 10% goal.
- **R&D loses the most people:** Research & Development has 133 leavers (about 56% of all leavers), followed by Sales with 92 and HR with 12.
- **Three roles drive most exits:** Laboratory Technician (62), Sales Executive (57) and Research Scientist (47) together account for about 70% of all leavers.
- **Young employees leave most:** the 26–35 age group has 116 leavers, nearly half of all exits. Attrition falls steadily with age, down to 8 leavers aged 55+.
- **Early tenure is the riskiest period:** attrition is highest in the first year at the company (around 35%+) and drops below about 10% after year 10.
- **Gender split:** 63.3% of leavers are male and 36.7% are female.

## 💡 Recommendations
- Focus retention efforts on **Research & Development and Sales**, especially Laboratory Technician, Sales Executive and Research Scientist roles.
- Improve **onboarding and early-career support** during the first 1–2 years, when employees are most likely to leave.
- Create **career growth and development paths** for employees aged 26–35.
- Run **exit and stay interviews** in the high-attrition roles to find the root causes.

## 🎛️ Features
- Filters for department, education, age group, job role and gender
- KPI cards for headcount, leavers, active employees, attrition rate, average age and average income
- Charts for top roles, age group, gender, department and tenure
- Gauge comparing attrition against the 10% target

## ▶️ How to Open
1. Download `HR_Analytics_Dashboard.pbix`.
2. Open it in **Power BI Desktop** (free from Microsoft).

## 👤 Author
**Ayush Shukla** – [LinkedIn](https://www.linkedin.com/in/ayush-shukla-92050a392)
