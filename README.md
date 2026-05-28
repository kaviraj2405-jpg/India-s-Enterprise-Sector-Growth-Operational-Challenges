# India Non-Agricultural Enterprises Analysis

## Project Overview
This Power BI project analyzes India's MSME non-agricultural enterprises sector using Excel, Power Query, DAX, and interactive visualizations.

The project focuses on:
- MSME growth analysis
- Gross Value Added (GVA)
- Workforce and salary analysis
- Workplace infrastructure
- Operational challenges
- Waste management insights

---

## Tools Used
- Excel
- Power Query
- Power BI
- DAX
- Data Cleaning
- Data Visualization

---

## Key Insights
- Uttar Pradesh leads in total MSME units
- Maharashtra dominates Urban GVA
- Kerala has highest average salary
- Power cuts and high-cost credit are major operational barriers
- Female workforce participation is higher in North-Eastern states

---

## Dashboard Preview

### Main Dashboard
![Dashboard](Images/dashboard_overview.png)

---

## Data Cleaning Process
- Removed duplicates
- Standardized categorical values
- Handled missing values
- Created fact and dimension tables
- Applied normalization techniques

---

## DAX Measures Used

```DAX
Total Units = SUM(FACT_MSME[NO_ENTERPRISES])

Total GVA = SUM(FACT_GVA[GROSS_VALUE_ADDED])

Avg Salary = AVERAGE('FACT_EMPLOYEES AND ANN SALARY'[ALL_ANN_SALARY])
```

---

## Project Outcome
This project helps identify:
- Regional economic disparities
- Workforce diversity
- Infrastructure gaps
- MSME operational barriers

---

## Author
Kaviraj K

Aspiring Data Analyst
