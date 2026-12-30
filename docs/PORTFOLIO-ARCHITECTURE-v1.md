# DATES — Portfolio Architecture v1.0

**Status:** Consolidated baseline  
**Branch:** `main`  
**Consolidated:** 2026-12-30  
**Purpose:** Defines the target architecture and quality standards for a cross-sector Data Analytics and Business Intelligence portfolio. Inclusion in `main` records the approved working baseline; it does not certify that the projects or website have passed release validation.

## 1. Purpose

DATES is a professional portfolio for Data Analyst, BI Analyst and broader analytics opportunities in Spain, Europe and remote international markets. It is organised around transferable analytical capabilities rather than a single industry or functional domain. Its primary audience is a recruiter or hiring manager who needs to understand, quickly and credibly:

1. What analytical problems the candidate can address.
2. How the candidate structures, prepares, models and analyses data.
3. What the resulting analysis looks like and what decisions it can inform.
4. Whether the technical work is inspectable and reproducible.

The portfolio must not depend on the visitor having a Power BI licence, account, desktop installation or GitHub knowledge.

## 2. Product principles

- **Evidence before claims:** list a tool or skill only at a level supported by an inspectable project or clearly stated experience.
- **Business question first:** every featured project starts with a decision problem, not a software screenshot.
- **Browser-first access:** core results and interactive demonstrations must work in a standard modern browser without sign-in.
- **Technical transparency:** source data, data dictionary, transformations, model, calculations, limitations and reproducibility instructions are accessible.
- **Honest technology labels:** a web recreation of an analytical result is labelled as a web implementation, not as Power BI.
- **Privacy by design:** no employer, client or personal data without explicit authorization. Demonstration data must be synthetic or openly licensed, with provenance documented.
- **Progressive disclosure:** the homepage is concise; detailed methodology belongs on individual case-study pages.
- **Responsive and accessible:** keyboard navigation, semantic HTML, readable contrast, mobile layouts, reduced-motion support and text alternatives.
- **Performance and resilience:** no essential content should depend on a third-party embed or an external data request at page-load time.

## 3. Audience journey

### Homepage (first 30–60 seconds)
The visitor should see:
- A clear professional headline and target role family (Data Analyst / BI Analyst / Analytics), suitable for Spain, Europe and international remote opportunities.
- A concise, factual profile and domain strengths.
- Two or three selected case studies, each with a concrete question and outcome.
- Links to CV, LinkedIn, contact and technical evidence.

### Case study (next 1–3 minutes)
The visitor should be able to:
- Understand the business context and analytical question.
- Explore the result using browser-based charts and filters.
- Read a short interpretation and decision implications.
- Inspect methodology, assumptions and limitations.
- Open the GitHub source and download supporting artefacts.

### Technical review (optional)
A technical reviewer can inspect code, data, model design, DAX/M, validation checks and the PBIX file using Power BI Desktop if they choose. The PBIX is supplementary, never the only way to see the result.

## 4. Information architecture

### Public website

- **Home** — professional positioning, selected work, competencies, research background and contact.
- **Projects** — curated index of case studies, not a dump of every exercise.
- **Case study detail** — one page per flagship project.
- **About / CV** — verified experience, education, methods and downloadable CV when validated.
- **Research** — selected publications relevant to analytical reasoning and domain knowledge.
- **Contact** — LinkedIn and professional email.

Navigation should remain shallow: a visitor should reach any featured case study in one click from the homepage.

### Case-study page template

1. Title and one-sentence value proposition.
2. Business context and decision to support.
3. Analytical questions.
4. Data provenance, period, grain, quality and limitations.
5. Interactive browser demonstration.
6. Key findings (only those calculated from the displayed data).
7. Recommended actions or decision implications, clearly separated from observed facts.
8. Method: transformations, data model, measures and analytical choices.
9. Validation and limitations.
10. Technical artefacts and repository links.

## 5. Proposed repository structure

This structure is a target architecture, not an instruction to move or delete existing files immediately.

```text
Dates/
├── index.html
├── assets/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── documents/
├── projects/
│   ├── index.html
│   ├── 01-global-development-analytics/
│   │   ├── README.md
│   │   ├── data/
│   │   ├── data-dictionary/
│   │   ├── power-query/
│   │   ├── model/
│   │   ├── dax/
│   │   ├── web-demo/
│   │   ├── evidence/
│   │   └── validation/
│   ├── 02-public-budget-execution/
│   │   └── ...
│   └── 03-business-performance/
│       └── ...
├── research/
│   └── index.html
├── about/
│   └── index.html
├── docs/
│   ├── PORTFOLIO-ARCHITECTURE-v1.md
│   ├── data-sources/
│   └── standards/
├── README.md
└── LICENSE
```

Existing root-level project artefacts and HTML visualisations should remain in place until their role, dependencies and links have been audited. Any later migration must preserve working URLs or provide redirects/compatibility links where feasible. The existing financial prototype branch is not deleted or silently renumbered; the structure above represents the revised target portfolio order.
## 6. Technical delivery model

### Public experience
Use static HTML, CSS and JavaScript hosted through GitHub Pages. Use a lightweight charting approach (for example Plotly.js or D3.js) where it materially improves exploration. Prefer locally stored, versioned project datasets for reproducible demos; do not make a chart depend on an external CSV at runtime.

### Power BI evidence
Power BI Desktop remains the authoring environment for the Power BI model and report. Each relevant project may provide:
- `.pbix` source file (downloadable, where repository size permits).
- PDF export and selected screenshots.
- DAX measures and Power Query M scripts.
- Model diagram and relationship documentation.
- A web demonstration built from the same documented dataset and analytical definitions.

The web demo is a separate implementation. It must not be described as a published Power BI report or imply feature parity unless verified.

### Repository and deployment
- Keep `main` as the production branch.
- Work on feature/documentation branches.
- Review changes through pull requests.
- Publish only after functional, content, responsive and link checks.
- Do not merge or deploy automatically as part of this architecture proposal.

## 7. Project portfolio strategy

Prioritise three complete case studies rather than many shallow examples. Organise them by transferable analytical capability, not by professional background or a single sector. Public administration, economics and territorial analysis are valuable application domains, but they must not define the limits of the candidate's market positioning. The order reflects the current development decision and does not imply that any case study is already complete.

The portfolio should demonstrate a coherent analytical workflow: understand a decision problem; acquire, integrate and validate data; model it; analyse performance, patterns or scenarios; communicate findings; and document limitations. Each case study should make clear which capabilities it evidences and which sector provides its context.

### 01 — Global Development & Wellbeing Analytics

**Purpose:** demonstrate end-to-end BI through the integration of global socioeconomic, demographic, health, education, technology and environmental indicators.

**Data ecosystem:** Gapminder's Systema Globalis and Fast Track repositories. They must be treated as complementary sources, not assumed to be one flat table. Several classic indicators (including GDP per capita, life expectancy, population and fertility) have been moved from Systema Globalis to Fast Track. The classic Gapminder dataset (142 countries, 1952–2007) remains a reference subset for validation and comparison, not the limit of the project.

**Initial analytical scope:** begin with country-year indicators that can be harmonised reliably. Candidate themes include GDP per capita (PPP), life expectancy, population, fertility, child mortality, CO₂ emissions, internet access and education. Exact indicator identifiers, definitions, units, source attribution, coverage and update status must be verified in the source catalog before inclusion; this list is provisional, not a claim that every series is currently available or comparable.

**Technical approach:** inspect the DDFcsv structure; ingest concepts, geographic entities and datapoints; build a controlled Power Query ingestion process; standardise eligible country-year observations into a documented analytical fact table; and retain source/version metadata. Do not flatten observations with additional dimensions into the same grain without an explicit modelling decision.

**Required proof:**
- Source inventory with indicator IDs, definitions, units, original sources, coverage and retrieval/version dates.
- Explicit separation of Systema Globalis and Fast Track inputs, including duplicate/overlap handling.
- Country, year and indicator dimensions with documented keys and relationships.
- Reproducible Power Query transformations and data-quality checks.
- DAX measures for temporal change, comparisons, rankings and indicator relationships.
- Validation against the classic Gapminder subset where indicator definitions and periods align.
- Browser demo, PBIX, model documentation and reproducibility instructions.
- A concise Data Sources & Limitations note: Gapminder harmonises information from multiple sources and may include estimates; coverage, methods and update frequency vary, so findings should be interpreted with appropriate caution.

### 02 — Public Budget Execution & Financial Performance

**Purpose:** demonstrate transferable capabilities in data integration, dimensional modelling, KPI design, performance analysis and variance interpretation, using public-budget execution as one applied domain. This case must not imply that the portfolio is limited to finance or public administration.

**Preferred source under evaluation:** a monthly open-data dataset from the Generalitat de Catalunya. The source schema, grain, API stability, historical coverage and licence must be inspected before the model is fixed. Keep observed official execution values separate from analytical estimates or forecasts.

**Required proof:** source and field audit; reproducible refresh; star schema; validated measures; transparent forecast assumptions; browser demo; PBIX and technical documentation.

### 03 — Business & Operational Performance Analytics

**Purpose:** demonstrate cross-sector business and operational analysis through KPI design, dimensional modelling, segmentation, trend analysis and decision communication. The case should use a concrete decision question and verifiable open or clearly synthetic data; it should not assume a particular industry before the dataset and question are selected.

The business domain, dataset and decision question must be selected and documented before implementation. Prefer openly licensed or clearly synthetic data. Do not invent a real client or claim operational deployment.

Existing Python/Plotly/D3 exercises can remain as supporting work or be upgraded into case studies only when they meet the same evidence standard. They should not be represented as completed Power BI implementations.
## 8. Quality gates

A project is not featured as a flagship case study until it passes all applicable checks:

- [ ] Business question and intended decision are explicit.
- [ ] Data source, licence, period, grain and synthetic/open status are documented.
- [ ] Data quality and row-count checks are reproducible.
- [ ] Model relationships and filter directions are documented and tested.
- [ ] Measures reconcile to independently calculated control totals.
- [ ] Forecast assumptions, cut-off date and scenario interpretation are explicit.
- [ ] Charts have meaningful titles, units, labels and accessible alternatives.
- [ ] Browser demo works without sign-in and without relying on private services.
- [ ] Mobile layout, keyboard access and error states are checked.
- [ ] Repository includes code, documentation and reproducibility instructions.
- [ ] Claims and conclusions are supported by the displayed data.
- [ ] No confidential or personal data is exposed.

## 9. Content and credibility rules

- Distinguish professional employment experience from self-directed portfolio projects.
- Present public-sector, financial and territorial knowledge as differentiating application domains, not as restrictions on the roles or industries targeted.
- Do not claim cross-sector experience from a portfolio case alone; describe transferable methods and distinguish them from professional employment experience.
- For international remote roles, state language proficiency accurately and check country-of-hire, time-zone, payroll and contractual eligibility for each vacancy.
- Label synthetic data prominently in the project and in the demo.
- Do not claim business impact, savings, adoption or deployment unless evidenced.
- Do not claim SQL, Power BI or other tool proficiency beyond what the portfolio demonstrates.
- Describe limitations and analytical uncertainty rather than hiding them.
- Keep publications as evidence of research and domain expertise, not as substitutes for BI project evidence.

## 10. Current-state audit and immediate decisions

Based on the current `feature/bi-powerbi-positioning` branch:
- The homepage already has a profile, skills, six analytical exercises, a working-method section, publications and contact.
- Existing projects are predominantly Python/Plotly/D3 visualisations; the page correctly says they are not Power BI business implementations.
- Some existing visualisations are embedded as iframes, and one D3 example loads a remote CSV at runtime. These dependencies require an audit for reliability, mobile usability and accessibility.
- The homepage is a long single page with a fixed desktop sidebar that becomes a stacked mobile navigation. It is serviceable as a prototype but needs a recruiter-first hierarchy and concise project previews.
- A financial budget-control project exists on a separate feature branch. Its dataset counts and forecast measures require validation before being presented publicly.

### Decisions for the next implementation phase

1. Complete the Gapminder ecosystem source inventory, beginning with Systema Globalis and Fast Track.
2. Verify exact indicator identifiers, definitions, units, sources, country coverage, time coverage and update status; resolve overlaps before loading data.
3. Build and validate one country-year ingestion path in Power Query, then compare eligible core indicators with the classic 1952–2007 reference subset.
4. Only after the first data model is validated, implement DAX measures and the browser demonstration.
5. Keep the public-budget project as the second flagship case; inspect the Generalitat dataset before reusing or adapting the earlier synthetic financial prototype.
6. Keep the public-budget project as an applied domain case; inspect the Generalitat dataset before reusing or adapting the earlier synthetic financial prototype.
7. Design the third case around a broadly transferable business or operational decision, with explicit data provenance and a documented analytical workflow.
8. Prepare the public profile and CV for Spain, Europe and international remote roles without implying universal geographic eligibility or unverified language proficiency.
9. Implement the homepage and project navigation against validated case-study content, not against unfinished project claims.

## 11. Definition of done for portfolio v1

The first public release is ready when:
- The homepage communicates the target role and strongest evidence within one screen.
- At least one flagship case study is complete and explorable in-browser.
- The case study links to inspectable technical evidence.
- All claims are accurate and all demo data is appropriately licensed or synthetic.
- The site is responsive, accessible at a practical baseline, fast and free of broken links.
- A recruiter can understand the project without creating an account or downloading software.
- The release has been reviewed on a feature branch and explicitly approved before merging to `main`.
