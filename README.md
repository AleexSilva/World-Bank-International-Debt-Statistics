## One-Page Summary

### Power BI Dashboard Implementation Summary
**World Bank International Debt Statistics Analysis**

---

**Project Objective**

Build an interactive Power BI dashboard analyzing 134 countries' external debt and GNI data (1970-2023) to identify debt sustainability risks, trends, and actionable insights for finance leadership (CFO, FP&A teams).

---

**Data Preparation Approach**

Transformed World Bank's wide-format dataset (62 year columns, 76,921 records, 574 indicators) into an optimized star schema through Power Query:

1. **Unpivoted** year columns to long format (country-series-year structure)
2. **Filtered** to two critical indicators: GNI (NY.GNP.MKTP.CD) and External Debt (DT.DOD.DECT.CD)
3. **Merged** GNI and Debt data via inner join on Country Code + Year
4. **Enriched** with country metadata (Income Group, Region from IDS_CountryMetaData.csv)
5. **Calculated** Debt-to-GNI Ratio directly in Power Query for performance
6. **Validated** data quality: removed 5 duplicates, handled nulls through inner join approach

**Result**: Clean dataset with 6,118 records, 134 countries, 54 years, 100% completeness for KPI calculations.

---

**Key Transformations Performed**

| Transformation | Tool | Purpose |
|----------------|------|---------|
| Wide-to-Long Pivot | Power Query | Convert 62 year columns to Year + Value rows |
| Series Filtering | M Language | Extract only GNI and Debt from 574 indicators |
| Inner Join Merge | Power Query | Combine GNI + Debt ensuring both exist |
| Metadata Lookup | Left Outer Join | Add Income Group, Region to fact table |
| Duplicate Removal | Table.Distinct | Eliminate 5 duplicate records |
| Data Type Enforcement | Power Query | Set proper types (Text, Integer, Decimal) |
| Reference Tables | Dimension tables | Create DimCountry, DimDate, DimSeries |

**Performance Optimizations**: Denormalized fact table includes Income Group and Region for faster filtering; marked DimDate as Date table for time intelligence; hidden technical columns from report view.

---

**Financial KPIs Implemented**

**KPI #1: Debt-to-GNI Ratio**  
Formula: `(Total Debt / GNI) × 100`  
2023 Result: Global average 51.57% (down from 61.9% in 2020)  
Interpretation: <30% sustainable, 30-60% manageable, 60-100% high risk, >100% critical

**KPI #2: Year-over-Year GNI Growth**  
Formula: `((Current GNI - Previous GNI) / Previous GNI) × 100`  
2023 Result: Average 6.0% growth  
Implementation: DAX measure using DATEADD for time intelligence

**KPI #3: Top 5 High-Risk Countries (2023)**  
1. Mozambique: 214.1%
2. Mongolia: 187.1%
3. Lebanon: 128.3%
4. Nicaragua: 127.8%
5. Montenegro: 127.1%

All five exceed 100% critical threshold, requiring immediate attention.