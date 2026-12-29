# Model design

## Tables

### Dimensions
- **DimProject**: one row per ProjectID. Descriptive attributes: ProjectName, Area, Region, StartDate, EndDate.
- **DimCategory**: one row per CategoryID. CategoryName and AnnualShare.
- **DimDate**: one row per calendar date. Use the M query in `power-query/DimDate.m`.

### Facts
- **FactBudget**: one row per project, category and budget month. Grain: ProjectID × CategoryID × MonthStart.
- **FactActuals**: one row per posted transaction. Grain: ActualLineID; each record carries project, category and PostingDate. Current synthetic data has one transaction per project/category/month.

## Relationships
Create one-to-many, single-direction relationships:
- DimProject[ProjectID] → FactBudget[ProjectID]
- DimProject[ProjectID] → FactActuals[ProjectID]
- DimCategory[CategoryID] → FactBudget[CategoryID]
- DimCategory[CategoryID] → FactActuals[CategoryID]
- DimDate[Date] → FactBudget[MonthStart]
- DimDate[Date] → FactActuals[PostingDate]

Mark DimDate as the date table. Do not relate the two fact tables directly. Keep dimension keys unique and fact foreign keys non-null.

## Forecast interpretation
Use a report-date slicer or an explicit as-of date so the forecast is evaluated at the selected reporting cut-off. The baseline forecast is actual spend through the cut-off plus remaining approved budget adjusted by the recent run-rate. Do not interpret a full-year selection as a mid-year forecast: at year-end, remaining budget is zero.

The current scenario parameter adjusts only the forecast component after the cut-off. This keeps incurred actuals unchanged.

## Validation checks
- Project dimension: 6 unique project keys.
- Category dimension: 4 unique category keys.
- FactBudget: 288 rows; 72 project-category combinations × 12 months.
- FactActuals: 288 rows.
- Annual approved budget: €476,000.
- All amounts are non-negative EUR values.
- Each project/category/month has one budget row and one synthetic actual row.
