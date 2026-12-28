# Textile Dispatch MIS Dashboard (Practice Project)

A one-page Excel dashboard for daily, weekly and monthly dispatch reporting. 
All data is randomly generated sample data.

![Dashboard](summary.jpeg)

## Features
- KPIs with target and previous-period comparison
- 4 charts, with slicer and timeline for the PivotCharts
- XLOOKUP and SUMIFS calculations
- Validation checks

## Derived Columns
Added to the 'tData' table on the Data sheet.

| Column | Formula | Purpose
| --- | --- | ---|
| Week_No | '=ISOWEEKNUM([@Data])' | ISO week number |
| Week_Start | '=[@Data]-WEEKDAY([@Date],2)+1' | Monday of the week |
| Month_Start | '=EOMONTH([@Date],-1)+1' | First day of the month |
| Year | '=YEAR([@Date])' | Calendar year |
| Product | '=XLOOKUP([@Product_Code],tProduct[Product_Code],tProduct[Product],"Not in master")' | Product name from master |
| Rate | '=XLOOKUP([@Product_Code], tProduct[Product_code], tProduct[Rate],0)' | Rate from master |
| Value | '=[@Dispatched_Mtrs]*[@Rate]' | Dispatch value |
| Pending_Mtrs | '=[@Order_Mtrs]-[@Dispatched_Mtrs]' | Metres not yet dispatched |
| Done_Flag | '=--([@Status]="Dispatched")' | 1 if status is Dispatched, else 0 |
| Qty_Flag | '=IF([@Dispatched_Mtrs]>[@Order_Mtrs],"Over-dispatch","OK")' | Finds over-dispatch |
| Rate_Flag | '=IF([@Rate]=0,"Missing rate","OK")' | Finds missing rates |
| Check_Flag | '=IF(AND([@Qty_Flag]="OK", [@Rate_Flag]="OK"),"OK","Check")' | Overall row check |


## Dashboard KPIs
- Dispatched metres
- Dispatch value (₹)
- Target achievement
- Average order metres
- Rejection %

 ## How to use
 1. Download the file and open it in Microsoft 365 Excel.
 2. Add data to the first 10 columns of the table on the Data sheet. Use the same column names, order and Status values (Dispatched, Partial, Pending). Derived columns fill automatically.
 3. Add any new products to 'tProduct' and new months to 'tTarget'.
 4. Click Refresh All and review the Checks sheet.
 5. Choose Day, Week or Month on the Summary sheet.

## Assumption
Target count all 7 days of the week.
