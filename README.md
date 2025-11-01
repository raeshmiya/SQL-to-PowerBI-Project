# 🚴‍♂️ Toman Bike Share Analytics Dashboard

SQL Server + Power BI | End-to-End Data Analysis & Reporting

---

## 📌 Project Overview

This project demonstrates my ability to model, query, and transform raw datasets using SQL Server, followed by building an interactive business dashboard in Power BI for executive decision-making.

The business request was to analyze Toman Bike Share performance, focusing on profitability, rider behavior, seasonal demand, and pricing strategy to drive future revenue optimization.

---

## 🎯 Objective

- To deliver a production-ready Power BI dashboard powered by a SQL-based data model, enabling stakeholders to understand:
- Hourly revenue & profitability trends
- Seasonal demand variations
- Rider type segmentation (casual vs. member)
- Demographic-driven performance insights
- Pricing strategy guidance for the next fiscal year

---

## ⭐ STAR Approach
### S | Situation

Toman Bike Share requested a BI solution to evaluate rider behavior, operational performance, and pricing opportunities using historical trip & operations data.
Raw datasets were provided as multiple CSV files.

### T | Task

- Consolidate multi-year bike share data
- Apply cost logic to compute revenue & profit
- Load curated SQL output directly into Power BI
- Build analytics dashboard aligned with brand colors and usability standards
- Provide pricing recommendation for next year

### A | Action

- Imported & merged CSV datasets into SQL Server
- Applied CTE logic to union data and enrich financial metrics
- Connected Power BI directly to SQL query output (Direct Query style approach)
- Performed DAX-based cleansing where needed
- Designed a clean, navigation-friendly dashboard
- Embedded a subtle animated bicycle GIF for enhanced UX

---

## SQL Query Used

```dax
WITH CTE AS (
    SELECT * FROM bike_share_yr_0
    UNION ALL
    SELECT * FROM bike_share_yr_1
)
SELECT
    dteday,
    season,
    a.yr,
    weekday,
    hr,
    rider_type,
    riders,
    price,
    COGS,
    riders * price AS revenue,
    riders * price - COGS * riders AS profit
FROM CTE a
LEFT JOIN cost_table b
    ON a.yr = b.yr;
```

**Data Flow Summary**

Raw CSV → SQL Server → Transform/Join/Calculate → Power BI Import via SQL Script → Visualization Layer

### R | Result

Delivered a dynamic dashboard with:
- Hourly Profit & Revenue Trends
- Seasonal Revenue Analysis
- Rider Demographics KPIs
- Interactive Filtering & Drilldowns
- Brand-consistent visual theme & design

This enabled data-driven pricing and demand planning decisions.

---

## 📊 Dashboard Snapshot

Due to workplace information security policies, the .pbix file cannot be uploaded from my corporate device.
However, the dashboard preview and all logic steps are included in this repository.

<img width="695" height="393" alt="image" src="https://github.com/user-attachments/assets/bff3d2b2-6926-4b51-8312-920525fadfd9" />

---

## 💡 Key Insights

### Demand & Revenue Patterns
- Stronger ridership on weekdays during peak commute hours, suggesting commuter-driven demand.
- Weekend usage uplift among casual riders, aligned with leisure activity profiles.
- Summer months peak in both revenue & volume, indicating strong seasonal behavior.

### Profitability
- Margins improve during peak commuting hours due to higher utilization
- Evening usage is high for casual users, presenting upsell opportunities

---

## 💰 Pricing Recommendation for Next Fiscal Year
### Overview

Given strong demand recovery and last year's price change, a balanced pricing strategy is recommended to maintain momentum while capturing value.

### Suggested Adjustment

📈 10–15% price increase range

| Scenario       | New Price (vs $4.99 baseline) |
| ------------- |:-------------:|
| 10% Increase     | $5.49 |
| 15% Increase	    | $5.7      |

### Strategy Rationale

- Keeps pricing competitive while testing market tolerance
- Avoids over-stretching repeat commuter base
- Provides flexibility to adjust based on seasonality & demand elasticity

### Recommended Execution Approach

- Tiered pricing — differentiate pricing for casual vs. subscribed riders
- Monitor early adoption metrics after rollout
- Evaluate competitive pricing landscape quarterly

---

## 🧰 Tools & Technologies

| Area     | Tool |
| ------------- |:-------------------------:|
| Data Processing    | SQL Server (T-SQL, CTEs, joins, calculated fields) |
| BI & Visualization	    | Power BI Desktop      |
| Scripting/Connectivity    | SQL Import Query to Power BI |
| File Formats    | CSV → SQL DB → PBIX      |

---
