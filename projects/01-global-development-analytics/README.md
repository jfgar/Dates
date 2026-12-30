# 01 — Global Development & Wellbeing Analytics

**Status:** planning / source audit  
**Portfolio role:** first flagship BI case study  
**Primary data ecosystem:** Gapminder Systema Globalis + Gapminder Fast Track  
**Reference subset:** classic Gapminder dataset (142 countries, 1952–2007)

## 1. Purpose

Build an extensible, reproducible BI solution to explore long-run global development and wellbeing. The case study will demonstrate data acquisition, source integration, Power Query transformations, dimensional modelling, DAX, analytical reasoning and browser-based communication.

The project is not a reproduction of a single Gapminder bubble chart. It is an analytical product built on a documented and refreshable data pipeline.

## 2. Analytical questions

The initial questions are:

- How have economic development and selected wellbeing indicators evolved across countries and regions?
- Do changes in GDP per capita move together with changes in life expectancy, and where do trajectories diverge?
- How do demographic transitions differ across countries and income groups?
- How do environmental and technological indicators vary with development levels?
- Which countries or regions show unusual trajectories that merit closer examination?

These are descriptive and comparative questions. Correlation must not be presented as causation.

## 3. Data sources and scope

### Primary source family

- [Systema Globalis](https://github.com/open-numbers/ddf--gapminder--systema_globalis): Gapminder's main combined fact-base, containing local and global statistics from many sources in DDFcsv format.
- [Fast Track](https://github.com/open-numbers/ddf--gapminder--fasttrack): a complementary DDF dataset maintained and updated manually. Several core indicators historically associated with Gapminder World have been moved here, including GDP per capita, life expectancy, population and fertility.

The official [Gapminder data page](https://www.gapminder.org/data/) lists Systema Globalis, Fast Track and a World Development Indicators repository as separate bulk-download resources. The first implementation will integrate Systema Globalis and Fast Track. World Development Indicators will not be added as a third overlapping feed until provenance, duplication and incremental value have been assessed.

### Classic reference subset

The classic Gapminder dataset (142 countries, 1952–2007; GDP per capita, life expectancy and population) will be retained as a validation/reference subset. It is not the full project dataset and should not be mistaken for a current feed.

## 4. Provisional indicator themes

The initial candidate themes are:

| Theme | Candidate indicator | Inclusion rule |
|---|---|---|
| Economy | GDP per capita, PPP / inflation-adjusted | Verify exact concept, PPP base, price basis and source |
| Health | Life expectancy at birth | Verify definition, sex coverage and projections |
| Demography | Total population | Verify unit, reference date and source |
| Demography | Total fertility rate | Verify age/period definition and projection status |
| Health | Under-five / child mortality | Verify denominator, age definition and estimation method |
| Environment | CO₂ emissions per capita | Verify production/consumption basis and unit |
| Technology | Internet use | Verify population denominator and definition |
| Education | School enrolment / attainment | Select a clearly defined series with adequate country-year coverage |

This is a candidate list only. An indicator enters the model only after its exact DDF concept, unit, description, original source, coverage, dimensions and update status have been checked.

## 5. DDF data structure and ingestion

Systema Globalis and Fast Track use the DDF data model and DDFcsv conventions. The source is not one flat CSV. It separates:

- **Concepts:** indicator definitions and metadata (including names, descriptions, units/formats where supplied, source and source URL).
- **Entities:** geographic and other categorical entities, including country identifiers and geographic groupings.
- **Datapoints:** indicator observations, commonly stored in separate files by concept and dimension keys.

The ingestion process must inspect the actual schema of each selected file. Many country indicators use geographic and time keys, but not every datapoint is guaranteed to have the same grain. Do not force indicators with sex, age, sector or other dimensions into a country-year-only fact table without preserving those dimensions.

### Proposed initial analytical model

- `DimCountry`: stable source country key, display name, ISO codes where available, and selected geographic groupings.
- `DimYear`: year key and calendar attributes.
- `DimIndicator`: source concept ID, display name, definition, unit, original source, source URL, domain/theme and metadata quality notes.
- `FactObservations`: one row per country × year × indicator for the initial compatible subset, with numeric value and source lineage.
- `DimSource` or source-lineage fields: source dataset, source version/commit or retrieval date, and refresh timestamp.

If later indicators require additional dimensions, extend the model explicitly (for example with `DimSex`, `DimAge` or a separate fact table). Preserve the source grain rather than aggregating away meaningful detail.

## 6. Power Query and refresh principles

1. Use versioned repository paths or pinned commits for reproducible validation.
2. Maintain a separate refresh path for current source snapshots.
3. Read source metadata and datapoints separately, then join by documented concept/entity keys.
4. Apply explicit type conversion, key validation, duplicate checks and missing-value handling.
5. Record source dataset, commit/version or retrieval timestamp.
6. Detect schema changes and fail visibly rather than silently dropping columns.
7. Keep raw/source-shaped data separate from the harmonised analytical layer.
8. Do not claim automatic scheduled refresh until it has been implemented and tested in the chosen hosting environment.

## 7. Validation

- Check unique keys in country and indicator dimensions.
- Check duplicate country-year-indicator observations at the selected grain.
- Check numeric conversion, plausible ranges and missing-value patterns.
- Compare eligible classic indicators against the classic reference subset for matching countries, years, definitions and units.
- Explain any differences caused by revised source data, changed definitions, harmonisation or updated estimates.
- Keep a validation log with row counts, date range, distinct countries, indicators and refresh/version metadata.

## 8. Limitations and attribution

Gapminder combines data from multiple original sources and may harmonise or estimate observations. Coverage, methodology and update frequency vary by indicator. Results should therefore be interpreted with appropriate caution, especially in cross-country and historical comparisons.

Attribute Gapminder and the original source where specified in the indicator metadata. Systema Globalis identifies its dataset licence as Creative Commons Attribution 4.0; verify the licence and attribution requirements of every additional source before redistribution.

## 9. Planned report experience

1. **Global Overview:** selected global indicators, coverage and long-run trends.
2. **Country & Region Comparison:** compare trajectories and distributions.
3. **Development Trajectories:** explore relationships between economic and wellbeing indicators.
4. **Thematic Analysis:** demographic, health, environmental, education and technology views as validated data become available.

The Power BI report will be the technical authoring artefact. A separate browser demo may reproduce selected analyses from the documented dataset; it must not be described as a published Power BI report.

## 10. Current status and next action

No source files have yet been loaded into Power BI. The next deliverable is the **Gapminder data inventory**, not a dashboard.

The inventory must record, for each candidate indicator:

- exact DDF concept ID and display name;
- source repository and datapoint file path;
- unit, definition and original source;
- dimension keys / grain;
- country and year coverage;
- missingness and duplicate checks;
- last source update / commit or retrieval date;
- licence and attribution notes;
- decision: include, defer or exclude, with reason.

Only after this inventory is reviewed should the first Power Query ingestion be implemented.
