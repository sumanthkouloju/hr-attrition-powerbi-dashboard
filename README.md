# HR Attrition Analytics Dashboard (Power BI)

![HR attrition dashboard](dashboard.png)

*Image: the dashboard's layout redrawn from the .pbix data model (same visuals, slicers and data; charts show employee counts and average satisfaction scores).*

Built during Manipal University Jaipur's **"Business Visual Analytics" Campus Immersion** (23–28 Nov 2026). I built the dashboard and co-presented the findings to faculty with a teammate.

## Goal
Help an HR team see **who is leaving and why**, on one page, using the public **IBM HR Employee Attrition** dataset (1,470 employees, 35 attributes).

## What's on the dashboard
**KPI cards**
- Total Employees
- Attrition Rate (DAX measure)

**Visuals**
1. Attrition distribution (donut)
2. Attrition by department
3. Attrition by age group (calculated age bands)
4. Attrition by work-life balance
5. Satisfaction score by attrition (job and environment satisfaction)
6. Monthly income vs tenure by attrition (line)

**Slicers:** Gender · Marital Status · Job Role · Education Field

## How it was built
- **Data:** IBM HR attrition dataset loaded into Power BI Desktop.
- **Modelling:** calculated age-band column; attrition flag used for the rate measure.
- **DAX measures (from the .pbix):**
  ```DAX
  Total_Employees  = COUNT('HR-Employee-Attrition'[EmployeeNumber])
  Attrition Count  = CALCULATE([Total_Employees], 'HR-Employee-Attrition'[Attrition] = "Yes")
  Active Employees = CALCULATE([Total_Employees], 'HR-Employee-Attrition'[Attrition] = "No")
  Attrition Rate   = DIVIDE([Attrition Count], [Total_Employees], 0)
  Ave Job Satisfaction = AVERAGE('HR-Employee-Attrition'[JobSatisfaction])
  ```
- **Design:** one-page layout; the four slicers filter every visual together.

## Key findings
- Attrition rate is **16.1%** (237 of 1,470 employees).
- Employees who left reported lower job and environment satisfaction (about 2.47 vs 2.78 on a 1–4 scale).
- The 25–35 age group has the most leavers (122), and the under-25 group has the highest share of leavers (38 of 97).

## Skills shown
Power BI · DAX · data storytelling · dashboard design · presenting to stakeholders

## Why it matters for marketing
The same workflow (clean data → define the KPI in DAX → segment → let the viewer slice) is how I build marketing dashboards for traffic, leads and campaign reporting.

> Dataset: IBM HR Analytics Employee Attrition (public sample dataset, 1,470 rows).
