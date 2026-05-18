# Pediatric Hospital Quality & Readmission Intelligence Dashboard

An interactive 3-page Power BI dashboard analyzing hospital readmission risk across 3,000+ US hospitals, with a pediatric-focused lens. Built using real CMS data and advanced Power BI techniques including star schema modeling, DAX measures, conditional formatting, and bookmark toggles.

---

## Dashboard Pages

### Page 1 — Executive Summary
 <img width="1567" height="888" alt="image" src="https://github.com/user-attachments/assets/1e6c56be-7417-4b0c-bde7-fe55e15f08f2" />


- **KPI Cards:** Average Excess Readmission Ratio, Total Hospitals Analyzed, Average Pediatric Safety Score
- **US Map:** Color-coded by state readmission ratio
- **Slicers:** Filter by Hospital Type, State, and Condition (Measure Name)
- All visuals are cross-filtered — clicking a state on the map dynamically updates every KPI card

---

### Page 2 — Readmission Deep Dive
 <img width="1553" height="871" alt="image" src="https://github.com/user-attachments/assets/ba05d5ad-cdfc-480a-a9fd-5c1a35f038c9" />


- **Bar Chart:** Top 20 hospitals by Avg Excess Readmission Ratio, sorted descending
- **Line Chart:** Readmission ratio by condition — Hip/Knee replacement has the highest excess readmission rate, COPD the lowest

---

### Page 3 — Benchmarking
 <img width="1571" height="879" alt="image" src="https://github.com/user-attachments/assets/32258b6e-ec90-48b5-84e1-dca5e2296455" />


- **Scatter Plot:** Each dot = one hospital, X = readmission ratio, Y = hospital rating
- **Conditional Formatting Table:** Hospitals flagged 🔴 High Risk or 🟢 Low Risk based on custom Risk Score
- **Bookmark Toggle:** Switch between "All Hospitals" and "Children's Hospitals Only" views

---

## Data Sources

| Dataset | Source | Description |
|---|---|---|
| Hospital Readmissions Reduction Program | [CMS](https://data.cms.gov/provider-data/dataset/9n3s-kdb3) | Excess readmission ratios by hospital and condition |
| Hospital General Information | [CMS](https://data.cms.gov/provider-data/dataset/xubh-q36u) | Hospital type, ownership, state, star rating |
| Pediatric Quality Indicators | Synthetic (AHRQ-modeled) | Pediatric safety scores, complication rates, discharge counts |

> Note: The pediatric quality dataset was synthetically generated to match AHRQ indicator structure, as the AHRQ HCUPnet portal was unavailable during development. In production, this would be replaced with actual facility-level AHRQ data joined on verified CCNs.

---

## Data Model

Star schema with 3 tables joined on **CMS Certification Number (Facility ID)**:

```
Readmissions (*) ──── (1) HospitalInfo ──── (*) PediatricQuality
```

- **HospitalInfo** = dimension table (one row per hospital)
- **Readmissions** = fact table (multiple rows per hospital, one per condition)
- **PediatricQuality** = fact table (pediatric-specific metrics per hospital)

CMS Certification Number was used as the join key rather than hospital name — names vary across datasets while CCN is a stable, government-assigned unique identifier.

---

## DAX Measures

### Avg Excess Readmission Ratio
```dax
Avg Excess Readmission Ratio = 
AVERAGE(Readmissions[Excess Readmission Ratio])
```

### Risk Score
```dax
Risk Score = 
DIVIDE(
    AVERAGE(Readmissions[Excess Readmission Ratio]) * (6 - AVERAGE(HospitalInfo[Hospital overall rating])),
    [Avg Excess Readmission Ratio]
)
```
Weights readmission performance against hospital quality rating. A hospital with both high readmissions and a low star rating receives the highest risk score.

### Rolling 12-Month Readmission Average
```dax
Rolling 12M Readmission Avg = 
CALCULATE(
    AVERAGE(Readmissions[Excess Readmission Ratio]),
    DATESINPERIOD(
        Readmissions[End Date],
        LASTDATE(Readmissions[End Date]),
        -12,
        MONTH
    )
)
```

### Risk Flag (Calculated Column)
```dax
Risk Flag = 
IF(
    [Risk Score] > 1.2, "High Risk",
    IF(
        [Risk Score] < 0.8, "Low Risk",
        "Medium Risk"
    )
)
```

---

## Advanced Techniques

| Technique | Implementation |
|---|---|
| **Star Schema** | 3 tables related via CMS Certification Number |
| **DAX Measures** | Risk Score, Rolling 12M Average, Avg Readmission Ratio |
| **Calculated Column** | Risk Flag (High/Medium/Low) per hospital row |
| **Conditional Formatting** | Table cells colored red/green by Risk Flag value |
| **Bookmarks** | Toggle between All Hospitals and Children's Hospitals Only |
| **Cross-filtering** | Map, slicers, and KPI cards all interact dynamically |

---

## Key Insights

- The national average Excess Readmission Ratio is **1.0** by CMS design — hospitals above 1.0 are underperforming
- **Hip/Knee replacement** has the highest average excess readmission ratio across conditions
- **COPD** has the lowest excess readmission ratio
- Risk Score thresholds (1.2/0.8) were set based on normalized score distribution — in production these would be calibrated using percentile-based cutoffs validated with clinical stakeholders

---

## Tools & Skills

- Power BI Desktop
- Power Query (M language)
- DAX
- Data modeling (star schema)
- CMS public datasets
