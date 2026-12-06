# HR Attrition Analytics Dashboard (Power BI)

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
- **DAX (illustrative pattern):**
  ```DAX
  Attrition Rate =
  DIVIDE(
      CALCULATE(COUNTROWS('HR-Employee-Attrition'), 'HR-Employee-Attrition'[Attrition] = "Yes"),
      COUNTROWS('HR-Employee-Attrition')
  )
  ```
- **Design:** one-page layout; the four slicers filter every visual together.

## Skills shown
Power BI · DAX · data storytelling · dashboard design · presenting to stakeholders

## Why it matters for marketing
The same workflow (clean data → define the KPI in DAX → segment → let the viewer slice) is how I build marketing dashboards for traffic, leads and campaign reporting.

> Dataset: IBM HR Analytics Employee Attrition (public sample dataset). Screenshot: `dashboard.png` *(to be added)*.
