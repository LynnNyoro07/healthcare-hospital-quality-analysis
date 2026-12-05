# Hospital Quality and Rating Availability Analysis

## Project Overview

This healthcare data analytics project explores hospital
rating availability and data quality across hospital
records in the United States using Microsoft Excel.

The objective is to identify unavailable ratings, assess
data completeness, and compare rating availability
across selected states.

## Business Questions

- How many hospital records are included in the dataset?
- What percentage have available overall ratings?
- What percentage have unavailable overall ratings?
- Which states have the most unavailable ratings?
- How does rating availability differ across selected states?

## Data Source

- Source: Centers for Medicare & Medicaid Services (CMS)
- Dataset: Hospital General Information
- Total records: 5,435
- Original columns: 38
- Dataset download date: November 12, 2026
- Dataset link: https://data.cms.gov/provider-data/dataset/xubh-q36u

## Tools and Skills

- Microsoft Excel
- Data cleaning and validation
- COUNTIF and COUNTBLANK
- Excel formulas
- PivotTables
- Data visualization
- Healthcare data interpretation

## Methodology

1. Downloaded the publicly available CMS dataset.
2. Imported the hospital records into Microsoft Excel.
3. Identified unavailable hospital overall ratings.
4. Checked for duplicate and missing facility IDs.
5. Calculated rating availability percentages.
6. Created PivotTables to summarize hospital records
   by state and rating category.
7. Compared unavailable rating percentages across
   Texas, Louisiana, and California.
8. Created charts to communicate key findings.

## Data Quality Summary

| Metric | Result |
|---|---:|
| Total hospital records | 5,435 |
| Available ratings | 3,166 |
| Unavailable ratings | 2,269 |
| Available rating percentage | 58.25% |
| Unavailable rating percentage | 41.75% |
| Duplicate facility IDs | 0 |
| Missing facility IDs | 0 |

## State Comparison

| State | Total Hospitals | Unavailable Ratings | Unavailable % |
|---|---:|---:|---:|
| Louisiana | 162 | 103 | 63.58% |
| Texas | 470 | 253 | 53.83% |
| California | 378 | 99 | 26.19% |

## Data Visualizations

### Hospital Rating Availability

![Rating Availability](Visualizations/rating_availability.png)

### Hospital Rating Unavailability by Selected State 

![State Comparison](Visualizations/state_comparison.png)

## Key Findings

- 41.75% of hospital records had unavailable overall
  ratings.
- Texas had 253 unavailable ratings.
- Louisiana had the highest unavailable rating
  percentage among the three selected states at 63.58%.
- California had the lowest unavailable rating
  percentage among the three selected states at 26.19%.
- Comparing percentages provides a more meaningful
  comparison when group sizes differ.

## Recommendations

- Investigate the reasons behind unavailable ratings.
- Monitor rating completeness across reporting periods.
- Use both counts and percentages in healthcare reports.
- Exclude unavailable ratings from numeric rating
  calculations while reporting their frequency separately.

## Limitations

Unavailable ratings do not necessarily indicate poor
healthcare quality.

This analysis focuses on rating availability rather
than clinical outcomes or hospital performance.

The results reflect the downloaded dataset snapshot
and may differ from newer CMS releases.

## Project Files

- [Download Excel Workbook](Analysis/Hospital_Ratings_Analysis.xlsx?raw=true)
- [Original CMS Dataset](Data/)
- [Data Visualizations](Visualizations/)
- [Executive Summary](reports/Executive_Summary.pdf)
  
## Conclusion

This project demonstrates the use of Microsoft Excel
to transform publicly available healthcare data into
meaningful insights through data validation, analysis,
visualization, and reporting.

## Author

Lynn Njeri

Aspiring Healthcare Data Analyst
