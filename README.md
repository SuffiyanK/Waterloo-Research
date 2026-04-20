# Canadian Energy Transition: A Multi-Model Econometric Study

> A journal-targeted empirical study examining the relationship between energy law frameworks, decarbonization outcomes, and economic performance across Canadian provinces and territories.

**Institution:** Waterloo's Institution for Sustainable Energy (WISE)
**Role:** Research Associate
**Supervisor:** Director of WISE
**Status:** Active — Phase 1 (Data Assembly)
**Language:** Python • **Analysis:** Econometric regression + descriptive statistics

---

## Overview

This research project investigates the drivers of energy consumption, the impact of energy policy, and the dynamics of the low-carbon transition across Canada's 13 provinces and territories. The study operationalizes five econometric models spanning descriptive, causal, dynamic, and probabilistic approaches, and contributes to the broader WISE mission of advancing sustainable energy solutions.

The work is being prepared for submission to a peer-reviewed energy economics journal. The first deliverable is a harmonized panel dataset combining public data from six Canadian federal and provincial sources, augmented with a manually constructed **Energy Law Framework Index (ELFI)** derived from the project's legal analysis.

---

## Research Questions

| # | Question | Approach |
|---|---|---|
| RQ1 | How does energy consumption influence economic output (GDP) across Canadian provinces and territories? | OLS with log-linear specification |
| RQ2 | How do differences in energy law frameworks affect electricity-sector decarbonization outcomes? | Panel regression with ELFI as key independent |
| RQ3 | What demographic, economic, climatic, and structural factors drive energy consumption? | Multivariate regression with fixed effects |
| RQ4 | Do energy transition outcomes exhibit persistence over time, and how do energy law frameworks influence these dynamics? | Dynamic panel model with lagged dependent variable |
| RQ5 | What factors influence the probability that a province or territory achieves a successful energy transition outcome? | Binary logistic regression |

Per the project's analytical plan, **Models 1, 2, and 3 form the core of the paper**, with Model 4 or Model 5 included as a supplementary robustness or extension analysis.

---

## Dataset

### Structure

A balanced panel, one row per **(jurisdiction, year)** pair covering all 13 Canadian provinces and territories, with 21 variables spanning economic, energy, demographic, climatic, legal, and structural dimensions.

### Core Variables

| Variable | Role | Unit | Source |
|---|---|---|---|
| `GDP` | Dependent (M1) | C$ (constant) | Statistics Canada |
| `Energy Consumption` | Dependent (M3) / Independent (M1, M2) | TJ or GWh | Canada Energy Regulator |
| `GHG Intensity` | Dependent (M2, M4) | tCO₂e/MWh | Environment and Climate Change Canada |
| `Renewable Share` | Dependent (M2, M4) | % | Canada Energy Regulator |
| `Transition Success` | Dependent (M5) | Binary (0/1) | Derived |
| `ELFI` | Independent (all models) | 0–25 index | Manually constructed from legal analysis |
| `Fossil Share`, `Hydro Share`, `Nuclear Share` | Independent | % | Canada Energy Regulator |
| `Carbon Pricing`, `Market Structure` | Independent | 0/1 / categorical | ECCC / provincial regulators |
| `Immigration`, `Population Growth`, `Urbanization` | Independent | persons / % | Statistics Canada |
| `HDD` (Heating Degree Days) | Independent | index | Environment Canada Climate Data |
| `Industrial Share` | Independent | % of GDP | Statistics Canada |
| `Electricity Price` | Independent | C$/kWh | Provincial regulators |
| `Per Capita Income` | Independent | C$/person | Statistics Canada |

Full variable specifications, including expected signs and theoretical justifications, are defined in `Statistical Model.docx` (Table 16).

### Data Sources

| # | Source | Role |
|---|---|---|
| 1 | [Statistics Canada](https://www.statcan.gc.ca/) | Economic and demographic variables |
| 2 | [Canada Energy Regulator (CER-REC)](https://apps.cer-rec.gc.ca/ftrppndc/dflt.aspx?GoCTemplateCulture=en-CA) | Energy consumption, generation mix, provincial profiles |
| 3 | Environment and Climate Change Canada | GHG emissions, carbon pricing |
| 4 | Natural Resources Canada | Energy use, efficiency, regional statistics |
| 5 | Environment Canada Climate Data | Heating Degree Days, weather controls |
| 6 | Provincial regulators (IESO, AUC, Hydro-Québec) | Jurisdiction-specific depth |

All sources are peer-review-defensible and widely cited in the Canadian energy economics literature.

---

## Methodology

The project proceeds in four phases. Each phase has an explicit deliverable, enabling supervisor sign-off before advancing.

```
Phase 1 — Data Assembly  (current)
    Download → harmonize → merge → validate
                      ↓
Phase 2 — Descriptive Analysis
    CAGR + summary statistics Excel deliverable
                      ↓
Phase 3 — Econometric Modeling
    RQ1–RQ5 regressions with diagnostics
                      ↓
Phase 4 — Manuscript Preparation
    Tables, figures, discussion, submission
```

### Phase 1–2 Deliverable — CAGR Dataset Workbook

An Excel workbook (one sheet per core variable) containing the panel data plus a Compound Annual Growth Rate (CAGR) column per jurisdiction. CAGR provides a single-number summary of growth trajectory — a standard pre-regression sanity check that also serves as a policy-facing descriptive statistic.

**Design principles:**

- **Plain-language labeling.** Every sheet, column, and chart is labeled so it can be read by a non-technical audience — assuming no familiarity with statistical notation or graph conventions.
- **Reproducibility.** A "Sources" sheet traces every data point to its origin and retrieval date.
- **Modularity.** The pipeline is split into numbered scripts (`01_download`, `02_clean`, `03_cagr`, `04_export`) so any phase can be re-run in isolation.

---

## Project Structure

```
Waterloo-Research/
├── README.md                        Project overview (this file)
├── CLAUDE.md                        AI-assistant project context
├── .gitignore
├── .claude/
│   ├── Statistical Model.docx       Authoritative research plan
│   └── Book1.xlsx                   Ontario wind-energy forecasting reference
├── data/                            [planned — gitignored]
│   ├── raw/                         Downloaded source files
│   └── processed/                   Cleaned panel dataset
├── scripts/                         [planned]
│   ├── 01_download_data.py
│   ├── 02_clean_and_combine.py
│   ├── 03_calculate_cagr.py
│   └── 04_export_to_excel.py
├── output/                          [planned]
│   └── WISE_Energy_Dataset_<date>.xlsx
└── docs/                            [planned]
    └── superpowers/specs/           Design specs per deliverable
```

---

## Technical Stack

| Layer | Tool | Rationale |
|---|---|---|
| Language | Python 3.11+ | Standard for Canadian energy / econometrics research |
| Data manipulation | `pandas` | Panel data, tidy transformations |
| Numerical / stats | `numpy`, `scipy.stats`, `statsmodels` | OLS, panel regression, logistic regression, diagnostics |
| Excel I/O | `openpyxl` | Preserves formulas, charts, formatting |
| Plotting | `matplotlib`, `seaborn` | Plain-language-labeled figures for non-technical review |
| Environment | `venv` + `pip` | Minimal, auditable dependencies |
| Documentation | Markdown + Microsoft Word (docx for institutional exchange) | Flexible, recruiter/supervisor dual audience |

---

## Current Status and Roadmap

| Milestone | Status |
|---|---|
| Project scope defined and documented | Complete |
| Data sources identified | Complete |
| Variable specification (21-column panel) | Complete |
| Phase 2 CAGR workbook design | In review (awaiting supervisor confirmation on scope + time range) |
| Phase 1 data downloads | Pending |
| Phase 1 dataset assembly | Pending |
| Phase 2 CAGR computation + Excel export | Pending |
| Phase 3 Model 1 (Energy → GDP) | Not started |
| Phase 3 Model 2 (Law → Decarbonization) | Not started |
| Phase 3 Model 3 (Determinants) | Not started |
| Phase 3 Model 4 or 5 (Dynamic / Probabilistic) | Not started |
| Phase 4 manuscript draft | Not started |

---

## Working Methodology

This project follows a disciplined research workflow emphasizing reproducibility and supervisor-facing communication:

- **Authoritative documentation.** `Statistical Model.docx` is the single source of truth for variable definitions, research questions, and hypotheses. All code and exports align with its specifications.
- **Phased deliverables.** Each phase produces a reviewable artifact (dataset, Excel workbook, regression tables, manuscript) before advancing. This matches journal peer-review cadence and enables course-correction at low cost.
- **Explanatory code.** Scripts are commented for non-specialist readers. Variable names match the docx's journal-ready terminology.
- **Defensible defaults.** Methodological choices (time ranges, estimator selection, functional forms) are chosen from the Canadian energy economics literature and documented, not invented.

---

## About WISE

Waterloo's Institution for Sustainable Energy advances research on clean-energy technologies, energy policy, and the socio-economic dimensions of the low-carbon transition. Its work spans engineering, economics, law, and public policy, with collaborations across Canadian federal and provincial regulators.

---

## License and Access

Research materials are developed under the direction of the WISE Institute. Publication and redistribution follow institutional and journal policies. This repository documents personal research contributions to the project.

---

## Contact

**Repository maintainer:** Suffiyan Khan ([@SuffiyanK](https://github.com/SuffiyanK))
