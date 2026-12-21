# Breast Cancer Screening Outreach Optimization

## Project Overview
This project applies Integer Linear Programming (ILP) to optimize the allocation of mobile mammography units across 10 selected high-risk U.S. states using CDC breast cancer incidence and mortality data.

## Business Problem
How can public health organizations efficiently allocate limited screening resources while prioritizing high-risk states and maintaining equitable coverage?

## Tools & Technologies
- R Programming
- lpSolve
- ggplot2
- Integer Linear Programming
- Sensitivity Analysis
- Data Visualization
- Prescriptive Analytics

## Model Constraints
- Total budget: $5,000,000
- Subsidized deployment cost per unit: $150,000
- Annual screenings per unit: 1,000
- Minimum units per state: 2
- Maximum units per state: 8
- Priority Score = Incidence Rate × Mortality Rate

## Key Findings

| Performance Metric | Result |
|---|---:|
| States Covered | 10 |
| Mobile Units Allocated | 33 |
| Projected Annual Screenings | 33,000 |
| Total Expenditure | $4,950,000 |
| Budget Utilization | 99% |
| Remaining Budget | $50,000 |
| Estimated Cost per Screening | $150 |

## Sensitivity Analysis

| Budget | Units | Projected Screenings |
|---|---:|---:|
| $4 Million | 26 | 26,000 |
| $5 Million | 33 | 33,000 |
| $6 Million | 40 | 40,000 |

Across the three budget scenarios, an additional $1 million in funding increases projected screening capacity by approximately 7,000 screenings.

## Strategic Recommendations
- Prioritize states based on breast cancer incidence and mortality rates.
- Maintain minimum screening coverage across all selected states.
- Incorporate unscreened population and geographic accessibility into future models.
- Evaluate additional funding opportunities to expand screening capacity.

## Data Source
[CDC - United States Cancer Statistics (USCS)](https://www.cdc.gov/united-states-cancer-statistics/)

## Academic Information
**University:** California State University, Sacramento  
**Program:** Master of Science in Business Analytics  
**Course:** MSBA 204 - Decision Analytics  
**Project Type:** Individual Project  
**Author:** Anagha Kuzikktil
