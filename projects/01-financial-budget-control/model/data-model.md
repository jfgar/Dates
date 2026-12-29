# Data model specification

## Grain
- FactBudget: one row per project, cost category and budget month.
- FactActuals: one row per project, cost category and posting date (one monthly posting per combination in this synthetic dataset).

## Tables and relationships
| From | To | Cardinality | Direction |
|---|---|---|---|
| DimProject[ProjectID] | FactBudget[ProjectID] | 1:* | Single |
| DimProject[ProjectID] | FactActuals[ProjectID] | 1:* | Single |
| DimCategory[CategoryID] | FactBudget[CategoryID] | 1:* | Single |
| DimCategory[CategoryID] | FactActuals[CategoryID] | 1:* | Single |
| DimDate[Date] | FactBudget[MonthStart] | 1:* | Single |
| DimDate[Date] | FactActuals[PostingDate] | 1:* | Single |

Mark DimDate as the date table. Use active relationships to both fact tables. Do not relate the fact tables directly.

## Snapshot and forecast convention
The budget covers January–December 2026. Actuals are deliberately frozen at 30 September 2026. This creates a genuine remaining-period forecast horizon for October–December. The model is a September reporting snapshot, not a claim about actual current organisational results.

## Validation checks
- Project dimension: 6 unique project keys.
- Category dimension: 4 unique category keys.
- Budget fact: 288 rows.
- Actual fact: 216 rows after the September snapshot cutoff.
- Annual approved budget: €476,000 (subject to decimal rounding).
- Actuals must not contain posting dates after 30 September 2026.
- No orphan project/category keys in either fact table.
- No negative budget or actual values in this synthetic baseline.

## Forecast interpretation
Baseline EAC is calculated as actual spend through the reporting cutoff plus the unspent approved budget for the remaining months, multiplied by the recent three-month actual-to-budget run-rate. This is intentionally transparent and explainable. It is not a statistical time-series model.
