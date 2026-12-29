# Financial Planning & Budget Control Dashboard

## Business case
A fictional European organisation monitors a €476,000 annual project portfolio across six projects and four cost categories. The dataset is fully synthetic and is designed for portfolio demonstration only.

## Analytical questions
- Approved budget, actual spend and budget utilisation.
- Absolute and percentage variance by project, area, region and cost category.
- Monthly spending trend and cumulative execution.
- Year-end forecast (EAC) based on year-to-date actuals and remaining budget phasing.
- What-if scenarios applying configurable uplift/downside assumptions to the baseline forecast.

## Data
- `data/dim_projects.csv`: project attributes.
- `data/dim_categories.csv`: cost categories and annual allocation shares.
- `data/fact_budget.csv`: monthly approved budget by project and category.
- `data/fact_actuals.csv`: monthly actual spend by project and category.

All amounts are EUR. Dates cover calendar year 2026. Data contains no real organisation, employee, beneficiary or supplier information.

## Model
Star schema with `DimProject`, `DimCategory`, and `DimDate` filtering both `FactBudget` and `FactActuals`. Relationships are one-to-many, single-direction from dimensions to facts. Project and category keys are stable surrogate-style business keys.

## Forecast methodology
Baseline EAC = actual spend to date + remaining approved budget multiplied by the recent run-rate factor. For a transparent first version, the run-rate factor is actual spend divided by budget for the latest three completed months. Scenario EAC applies a user-controlled percentage adjustment to the remaining forecast component, not to actuals already incurred.

## Limitations
This is a demonstration model, not an accounting system. It does not model commitments, accruals, VAT, restricted funding, multi-currency transactions, or revisions to approved budgets. Forecasts are illustrative and should be validated against operational context.

## Build sequence
1. Load CSVs in Power BI Desktop.
2. Create the star schema and date table.
3. Apply the Power Query steps and DAX measures documented in the repository.
4. Build the executive and diagnostic report pages.
5. Validate totals against source tables before publishing screenshots.
