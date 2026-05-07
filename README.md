# Café Sales Data Cleaning and Analysis 📊

## Project Overview
Cleaned and analyzed a real world dirty café sales dataset from Kaggle containing 10,002 rows and 8 columns. Identified data quality issues, standardized inconsistent values, and built a dashboard to surface actionable business insights.

## Tools Used
- Microsoft Excel
- Pivot Tables and Pivot Charts
- Data Cleaning and Validation

## Data Cleaning Summary
| Column | Issue | Rows Fixed |
|---|---|---|
| Item | Blanks | 3,333 |
| Quantity | Blanks | 138 |
| Price Per Unit | Blanks, Errors, Unknown | 533 |
| Total Spent | Blanks, Errors, Unknown | 502 |
| Payment Method | Errors, Blanks | 2,885 |
| Location | Errors, Blanks | 3,623 |
| Transaction Date | Errors, Blanks | 301 |
| **Total Cells Cleaned** | | **11,315** |

## Key Findings
- Unknown payment method represented 31% of total revenue — major data capture issue
- Unknown location represented 40% of total revenue
- Juice was the top selling item followed closely by Coffee
- All 8 menu items performed within a tight range showing a well balanced menu

## Business Insights
The high rate of missing payment and location data suggests a POS system configuration issue requiring immediate attention to improve business decision making.
