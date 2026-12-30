# Gapminder Data Inventory — Audit Specification

**Project:** 01 — Global Development & Wellbeing Analytics  
**Status:** template / to be populated from source files  
**Primary repositories:** Systema Globalis and Fast Track  
**Reference:** classic Gapminder (1952–2007)

## Objective

Create an evidence-based inventory of candidate indicators before loading data into Power BI. Do not populate coverage, update dates, row counts or indicator identifiers from memory or assumptions; inspect the live source files and record the retrieval commit/date.

## Source catalog

| Field | Description |
|---|---|
| `source_dataset` | Systema Globalis or Fast Track |
| `source_repository` | Canonical GitHub repository URL |
| `source_commit` | Commit SHA used for the audit snapshot |
| `retrieved_at_utc` | Timestamp when the source was inspected |
| `license` | Dataset licence and source-level exceptions |

## Indicator inventory

| Field | Description |
|---|---|
| `concept_id` | Exact DDF concept identifier |
| `indicator_name` | Human-readable name from concept metadata |
| `description` | Definition, retaining the source meaning |
| `unit` | Exact unit / scale from source metadata |
| `domain` | Analytical theme |
| `original_source` | Institution or dataset named by Gapminder |
| `source_url` | Original source URL, if supplied |
| `datapoint_file` | Exact repository path |
| `dimension_keys` | All keys in the datapoint file (not only geo/time) |
| `grain` | One observation per combination of dimension keys |
| `country_coverage` | Distinct countries/geographies in the selected file |
| `year_min` / `year_max` | Observed period |
| `missingness` | Null/blank and absent-observation profile |
| `duplicate_check` | Duplicate count at the declared grain |
| `update_status` | Evidence-based update status / latest source change |
| `classic_reference_match` | Exact, partial, unavailable or not applicable |
| `decision` | Include / defer / exclude |
| `decision_reason` | Brief evidence-based rationale |

## Initial candidates

| Theme | Candidate concept | Dataset to inspect | Status |
|---|---|---|---|
| Economy | GDP per capita, PPP / inflation-adjusted | Fast Track | Pending exact concept and definition check |
| Health | Life expectancy at birth | Fast Track | Pending exact concept and definition check |
| Demography | Total population | Fast Track | Pending exact concept and definition check |
| Demography | Total fertility rate | Fast Track | Pending exact concept and definition check |
| Health | Under-five / child mortality | Systema Globalis and/or Fast Track | Pending exact concept and definition check |
| Environment | CO₂ emissions per capita | Systema Globalis and/or Fast Track | Pending definition and dimension check |
| Technology | Internet use | Systema Globalis | Pending exact concept and definition check |
| Education | Enrolment / attainment | Systema Globalis | Pending exact concept and definition check |

The candidate list is not confirmation of current availability, continuity or comparability. Resolve these questions from the actual source metadata and datapoint files.

## Acceptance checks before Power Query implementation

- [ ] Systema Globalis and Fast Track source commits are recorded.
- [ ] Exact concept IDs and datapoint file paths are verified.
- [ ] Units, definitions and original sources are captured.
- [ ] All datapoint dimension keys and grain are understood.
- [ ] Duplicate and missing-value checks are documented.
- [ ] Country and time coverage are measured from the data.
- [ ] Overlapping indicators between repositories are reconciled.
- [ ] Classic reference matching rules are explicit.
- [ ] Attribution and licence are documented.
- [ ] Include/defer/exclude decisions are recorded.

## Source links

- [Gapminder data download and documentation](https://www.gapminder.org/data/)
- [Systema Globalis repository](https://github.com/open-numbers/ddf--gapminder--systema_globalis)
- [Fast Track repository](https://github.com/open-numbers/ddf--gapminder--fasttrack)
- [Open Numbers DDF documentation](https://open-numbers.github.io/ddf.html)
- [Classic Gapminder data package](https://github.com/jennybc/gapminder)
