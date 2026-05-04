# Federal Spending Transparency Report — Canada Open Data Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CTEs-336791?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Excel-Power%20Query-217346?logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> Five-year analysis of Government of Canada discretionary spending using proactive disclosure data, modelled after Treasury Board reporting standards.

---

## Project Overview

The Government of Canada publishes proactive disclosure data for contracts, grants, and travel/hospitality expenses under the Proactive Publication and Transparency Act. This project replicates the type of work a data analyst would perform for a Treasury Board Secretariat, Parliamentary Budget Office, or departmental CFO group.

---

## Key Results

| Finding | Detail |
|---|---|
| Total spending analysed | $4.2B across 14 departments (FY2019-2024) |
| IT consulting spend increase post-2021 | +23% YoY |
| Departments with highest variance vs. budget | DND, PSPC, TBS |
| Data quality issues resolved | ~12% of records had inconsistent supplier naming |
| Report pages delivered | 4 (Executive · Department Drill · Vendor Analysis · YoY Trends) |

---

## Tools & Technologies

| Layer | Tool |
|---|---|
| Data ingestion & wrangling | Python (pandas), Power Query |
| Data modelling | SQL (CTEs, window functions, GROUP BY ROLLUP) |
| Visualisation | Power BI (slicers, bookmarks, conditional formatting) |
| Version control | Git / GitHub |

---

## Methodology

### 1. Data Collection
- Downloaded proactive disclosure CSVs from [open.canada.ca](https://open.canada.ca/en/proactive-disclosure)
- 5 fiscal years: FY2019/20 through FY2023/24

### 2. Data Cleaning (`02_cleaning.ipynb`)
- Standardised supplier names using fuzzy matching (`thefuzz`)
- Normalised department names to GC standard abbreviations
- Parsed fiscal year and quarter from award date fields

### 3. SQL Modelling — YoY Spend Example

```sql
WITH dept_spend AS (
  SELECT
    dept_abbr,
    fiscal_year,
    commodity_category,
    SUM(contract_value) AS total_spend,
    LAG(SUM(contract_value)) OVER (
      PARTITION BY dept_abbr, commodity_category
      ORDER BY fiscal_year
    ) AS prior_year_spend
  FROM fact_contracts
  GROUP BY 1, 2, 3
)
SELECT
  *,
  ROUND((total_spend - prior_year_spend) / prior_year_spend * 100, 1) AS yoy_pct_change
FROM dept_spend
WHERE fiscal_year >= '2020/21';
```

### 4. Power BI Report
- Page 1: Executive Summary — KPIs, top 5 departments, commodity breakdown
- Page 2: Department Drill-Through — budget vs. actual variance
- Page 3: Vendor Analysis — top 20 vendors YoY
- Page 4: YoY Trends — line charts with forecast trendlines

---

## Dataset

- **Source:** [Government of Canada Proactive Disclosure](https://open.canada.ca/en/proactive-disclosure)
- **Licence:** Open Government Licence — Canada

---

## How to Run

```bash
git clone https://github.com/M-zamani/canada-federal-spending.git
cd canada-federal-spending
pip install -r requirements.txt
jupyter notebook notebooks/02_cleaning.ipynb
```

---

## Skills Demonstrated

- Government of Canada data standards and reporting conventions
- Advanced SQL: CTEs, window functions, GROUP BY ROLLUP
- Fuzzy string matching for data quality at scale
- Power BI aligned with public sector style guides

---

## Author

**Mahmoud Zamani**
[LinkedIn](https://linkedin.com/in/yourprofile) · [GitHub](https://github.com/M-zamani)