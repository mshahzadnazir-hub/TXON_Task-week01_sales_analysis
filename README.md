# TXON_01
Week 01 task of the TXON Business Analytics Internship.
Made by: Muhammad Shahzad Nazir

## What this project is
I took a sales dataset of 180 orders, cleaned it, and built a summary and dashboard in Excel.

## Files
- `TXON_Week01_Sales_Analysis.xlsx` - the full workbook

## Sheets in the workbook
| Sheet | What it has |
|---|---|
| Dashboard | KPI cards, 6 charts and written key findings |
| Raw_Sales_Data | The original data, not changed |
| Data_Dictionary | What each column means |
| Working_Data | Copy of the data with duplicate and issue flags |
| Price_List | Standard price and cost for each product (used for lookups) |
| Cleaned_Data | Cleaned data plus formulas for order value, discount, profit and margin |
| Missing_Values_Audit | Which values are missing and how I handled them |
| Cleaning_Log | Every fix I made |
| QA_Checks | Checks that the cleaned data adds up |
| Business_Analysis | Summary tables by region, category, channel, payment status and month |

## What I cleaned
- Fixed dates written in different formats (for example 14/03/2025 and 2025/07/21)
- Fixed capital letters and extra spaces (for example "north " and " paid ")
- Found 1 duplicate order (ORD-1026) and left it out of the totals
- Left 6 missing values blank and kept those orders out of the calculations that need them
- Left out 1 order with quantity 0 and 1 order with a discount of 125%
- Flagged ORD-1100: its price matches Headphones, not Wireless Mouse

## Formulas used
SUMIFS, COUNTIFS, COUNTIF, COUNTBLANK, VLOOKUP, INDEX/MATCH, IF, IFERROR

## Main results
- Net order value: $21,409
- Gross profit: $9,565 (44.9% margin)
- North is the top region, Clothing is the top category, Retail Store is the top channel
- About 29% of net order value is from refunded orders

## Notes
- Net order value counts all payment statuses, so it is not the same as cash collected.
- Gross profit does not include operating expenses.
- The data has no records for November and December 2025.