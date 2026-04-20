# Canadian Energy Transition — Multi-Model Econometric Study

> Journal-targeted empirical research on the relationship between energy law, decarbonization, and economic output across all 13 Canadian provinces and territories — spanning 5 econometric models, 21 variables, 6 authoritative data sources, and a custom-built Energy Law Framework Index (ELFI).

**Institution:** Waterloo's Institution for Sustainable Energy (WISE) • **Role:** Research Associate

---

## At a Glance

- **5 econometric models** spanning OLS, panel regression, dynamic panel estimation, and binary logistic classification
- **13 jurisdictions × 13+ years of historical data** = 170+ balanced-panel observations
- **21-variable harmonized dataset** integrating economic, energy, demographic, climatic, legal, and structural indicators
- **6 federal and provincial data sources** (Statistics Canada, Canada Energy Regulator, ECCC, Natural Resources Canada, Environment Canada Climate Data, provincial regulators)
- **Custom-built Energy Law Framework Index (ELFI)** scored 0–25 across all jurisdictions from primary legal analysis
- **4-stage modular ETL pipeline** with phase-level reproducibility and supervisor-checkpointed deliverables
- **5 research questions, 15+ formally stated hypotheses** with expected signs pre-registered per variable
- **Dual-audience deliverables** — plain-language labeled Excel workbooks and journal-formatted regression tables

---

## Research Contribution

The study quantifies the causal relationship between energy policy frameworks and decarbonization outcomes across Canadian provinces, a question that has been qualitatively debated but rarely subjected to unified empirical testing. Contributions:

- **First known Canadian-panel application of a custom Energy Law Framework Index (ELFI)** as a quantitative regressor
- **Joint estimation across static, dynamic, and probabilistic specifications** — isolating contemporaneous, path-dependent, and threshold effects in the same panel
- **Policy-facing and journal-facing outputs from a single pipeline** — the same harmonized dataset feeds both Armagan-review Excel workbooks and submission-ready regression tables

---

## Technical Architecture

- **Panel data econometrics** (`statsmodels`) — fixed-effects and random-effects estimation across 13 jurisdictions
- **Dynamic panel modeling with lagged dependent variables** for Model 4 (persistence and path-dependency)
- **Binary logistic classification** for Model 5 (probability of energy transition success above threshold)
- **Modular ETL pipeline** — numbered scripts (`01_download → 02_clean → 03_cagr → 04_export`) enabling phase isolation and cheap re-runs
- **Multi-source data harmonization** across 6 Canadian federal and provincial datasets with source-traceable provenance
- **Custom index construction** — ELFI scored manually from primary legal analysis across 13 jurisdictions
- **Formula-preserving Excel export** (`openpyxl`) with per-variable worksheets, embedded CAGR calculations, and full source traceability
- **Plain-language output layer** — separate internal and presentation naming schemes so technical columns map to recruiter-/supervisor-readable labels
- **Reproducibility by design** — every figure and table regenerable from the raw-data stage via a single-command pipeline

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Data manipulation | pandas, NumPy |
| Econometrics | statsmodels, scipy.stats, linearmodels |
| Classification | scikit-learn |
| Excel I/O | openpyxl |
| Visualization | matplotlib, seaborn |
| Notebooks | Jupyter |
| Environment | venv + pip |
| Version control | Git, GitHub |

---

## Models and Research Questions

| Model | Research Question | Dependent Variable | Estimator |
|---|---|---|---|
| **M1** | How does energy consumption influence GDP across provinces? | log(GDP) | OLS (log-linear) |
| **M2** | How do energy law frameworks affect decarbonization? | GHG intensity / renewable share | Panel regression |
| **M3** | What drives energy consumption across jurisdictions? | log(Energy Consumption) | Multivariate regression with fixed effects |
| **M4** | Do transition outcomes persist, and how does ELFI shape the dynamics? | Lagged GHG / renewable share | Dynamic panel |
| **M5** | What predicts the probability of a successful energy transition? | Binary (renewable ≥ 75% or GHG below threshold) | Logistic regression |

**Core paper:** Models 1, 2, 3. **Supplementary robustness:** Model 4 or Model 5.

---

## Dataset

### Core Variables (selected from 21-variable panel)

| Variable | Role | Unit | Source |
|---|---|---|---|
| GDP | Dependent (M1) | C$ (constant) | Statistics Canada |
| Energy Consumption | Dependent (M3) / Independent (M1) | TJ or GWh | Canada Energy Regulator |
| GHG Intensity | Dependent (M2, M4) | tCO₂e/MWh | ECCC |
| Renewable Share | Dependent (M2, M4) | % | Canada Energy Regulator |
| Transition Success | Dependent (M5) | 0/1 | Derived |
| ELFI | Independent (all models) | 0–25 index | **Manually constructed** |
| Fossil / Hydro / Nuclear Share | Independent | % | Canada Energy Regulator |
| Carbon Pricing | Independent | 0/1 | ECCC |
| Market Structure | Independent | Crown / Hybrid / Deregulated | Provincial regulators |
| HDD (Heating Degree Days) | Independent | index | Environment Canada Climate Data |
| Immigration / Population Growth / Urbanization | Independent | persons / % | Statistics Canada |
| Industrial Share / Electricity Price / Per Capita Income | Independent | % / C$/kWh / C$/person | StatsCan + regulators |

Full variable specifications (units, expected signs, theoretical justifications) are in **`Statistical Model.docx`** — the authoritative research plan.

### Data Sources

| # | Source | Role |
|---|---|---|
| 1 | [Statistics Canada](https://www.statcan.gc.ca/) | Economic and demographic variables |
| 2 | [Canada Energy Regulator (CER-REC)](https://apps.cer-rec.gc.ca/ftrppndc/dflt.aspx?GoCTemplateCulture=en-CA) | Energy consumption, generation mix, provincial profiles |
| 3 | Environment and Climate Change Canada | GHG emissions, carbon pricing |
| 4 | Natural Resources Canada | Energy use, efficiency, regional statistics |
| 5 | Environment Canada Climate Data | Heating Degree Days, weather controls |
| 6 | Provincial regulators (IESO, AUC, Hydro-Québec) | Jurisdiction-specific depth |

---

## Engineering Practices

- **Reproducibility.** Entire pipeline regenerable from raw source files via numbered scripts. Every Excel deliverable ships with a Sources sheet tracing each cell to source + retrieval date.
- **Phase-gated deliverables.** Each phase produces a reviewable artifact (harmonized dataset → CAGR workbook → regression tables → manuscript) before advancing, matching journal peer-review cadence.
- **Modularity.** ETL split into isolated numbered scripts — scope changes re-run only affected steps, not the full pipeline.
- **Documentation-as-code.** `Statistical Model.docx` is the single source of truth for variable definitions; all code aligns with its journal-ready naming.
- **Dual-audience output layer.** Internal names are code-friendly (`gdp_real_cad`); presentation names are plain English with units (`GDP — Real (C$ billions)`). Separation enforced at export time.
- **Version control.** Git with phase-level commit checkpoints and a remote mirror on GitHub for supervisor review.

---

## Project Structure

```
Waterloo-Research/
├── README.md                      Overview (this file)
├── CLAUDE.md                      AI-assistant project context
├── Statistical Model.docx         Authoritative research plan — 5 models, 21 variables, 15+ hypotheses
├── Book1.xlsx                     Ontario wind-energy forecasting reference
├── .gitignore
├── data/                          [planned — gitignored]
│   ├── raw/                       Source files from the 6 data providers
│   └── processed/                 Harmonized panel dataset
├── scripts/                       [planned]
│   ├── 01_download_data.py
│   ├── 02_clean_and_combine.py
│   ├── 03_calculate_cagr.py
│   └── 04_export_to_excel.py
├── output/                        [planned]
│   └── WISE_Energy_Dataset_<date>.xlsx
└── docs/                          [planned]
    └── superpowers/specs/         Design specs per deliverable
```

---

## Current Status

| Milestone | Status |
|---|---|
| Project scope defined, variable specification locked | Complete |
| Data sources identified and documented | Complete |
| Phase 2 CAGR workbook design | In review — awaiting supervisor confirmation on scope + time range |
| Phase 1 data ingestion pipeline | Pending |
| Phase 1 harmonized panel dataset | Pending |
| Phase 2 CAGR computation + Excel export | Pending |
| Phase 3 Model 1 (Energy → GDP) | Not started |
| Phase 3 Model 2 (Law → Decarbonization) | Not started |
| Phase 3 Model 3 (Determinants) | Not started |
| Phase 3 Model 4 or 5 (Dynamic / Probabilistic) | Not started |
| Phase 4 manuscript draft | Not started |

---

## Methodology Philosophy

- **Defensible defaults over invented methods.** Estimators, time windows, and functional forms are chosen from published Canadian energy economics literature and documented inline.
- **Expected signs pre-registered.** Every regressor has a theoretically predicted sign before estimation, preventing specification search.
- **Sanity-check before inference.** CAGR and summary statistics are produced and reviewed before any regression runs — catches data-integrity issues while cheap.
- **Plain-language outputs by default.** Every Excel sheet, chart, and code block is labeled so non-technical stakeholders can read it without statistical training.

---

## About WISE

Waterloo's Institution for Sustainable Energy advances research on clean-energy technologies, energy policy, and the socio-economic dimensions of the low-carbon transition — spanning engineering, economics, law, and public policy, with active collaborations across Canadian federal and provincial regulators.

---

## Contact

**Maintainer:** Suffiyan Khan · [@SuffiyanK](https://github.com/SuffiyanK)
