# DATES — Portfolio Architecture v1.0

**Status:** Proposed architecture for review  
**Branch:** `docs/portfolio-architecture-v1`  
**Base:** `feature/bi-powerbi-positioning`  
**Production status:** Not published; this document does not modify `main`.

## 1. Purpose

DATES is a professional portfolio for BI Analyst / Power BI Analyst opportunities in Spain and remote international markets. Its primary audience is a recruiter or hiring manager who needs to understand, quickly and credibly:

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
- A clear professional headline and target role.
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
│   ├── 01-financial-budget-control/
│   │   ├── index.html
│   │   ├── README.md
│   │   ├── data/
│   │   ├── data-dictionary/
│   │   ├── model/
│   │   ├── power-query/
│   │   ├── dax/
│   │   ├── web-demo/
│   │   ├── evidence/
│   │   └── validation/
│   ├── 02-business-performance/
│   │   └── ...
│   └── 03-territorial-intelligence/
│       └── ...
├── research/
│   └── index.html
├── about/
│   └── index.html
├── docs/
│   ├── PORTFOLIO-ARCHITECTURE-v1.md
│   └── standards/
├── README.md
└── LICENSE
```

Existing root-level project artefacts and HTML visualisations should remain in place until their role, dependencies and links have been audited. Any later migration must preserve working URLs or provide redirects/compatibility links where feasible.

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

Prioritise three complete case studies rather than many shallow examples:

### 01 — Financial Planning & Budget Control
**Purpose:** demonstrate financial BI, budget execution, dimensional modelling, DAX, forecasting and scenario analysis.

Required proof:
- Synthetic EUR data with explicit as-of date and documented grain.
- Star schema and validated relationships.
- Measures with tested filter behaviour.
- Forecast assumptions and scenario controls.
- Executive and diagnostic views.
- Browser demo, PBIX, PDF and technical documentation.

### 02 — Business Performance Analytics
**Purpose:** demonstrate business-oriented KPI design, dimensional modelling, performance analysis and clear communication.

The business domain, dataset and decision question must be selected and documented before implementation. Do not invent a real client or claim operational deployment.

### 03 — Territorial & Socioeconomic Intelligence
**Purpose:** demonstrate spatial and socioeconomic analysis, geographic comparison and the ability to connect quantitative indicators to territorial context.

Use transparent sources, explain geographic and temporal comparability, and distinguish descriptive association from causal claims.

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

1. Approve this information architecture before changing the homepage.
2. Audit existing asset paths, embedded HTML, external dependencies and mobile behaviour.
3. Correct and validate the financial project's dataset documentation and DAX before building the web demo.
4. Build one complete case study end-to-end before starting projects 02 and 03.
5. Only then implement the homepage and project navigation against the validated case-study content.

## 11. Definition of done for portfolio v1

The first public release is ready when:
- The homepage communicates the target role and strongest evidence within one screen.
- At least one flagship case study is complete and explorable in-browser.
- The case study links to inspectable technical evidence.
- All claims are accurate and all demo data is appropriately licensed or synthetic.
- The site is responsive, accessible at a practical baseline, fast and free of broken links.
- A recruiter can understand the project without creating an account or downloading software.
- The release has been reviewed on a feature branch and explicitly approved before merging to `main`.
