# Waterloo Research — Energy Consumption Statistical Model

## Project Context

**Role:** Research Associate at Waterloo's Institution for Sustainable Energy (WISE)
**Sponsor:** Armagan, Director of WISE (connection made via older brother's prior 2-month CS contract with him)
**Mission alignment:** WISE advances sustainable energy solutions — this project contributes to understanding and optimizing energy usage patterns.

## Assignment — 5-Model Econometric Study

Per `.claude/Statistical Model.docx` (authoritative source of truth), the project is a journal-targeted empirical study across Canadian provinces and territories with **five models**:

| # | Focus | Dependent | Key Independents |
|---|-------|-----------|------------------|
| 1 | Energy → Economy | GDP (log) | Energy consumption + demographics + structure |
| 2 | Law → Decarbonization | GHG intensity (2A) / Renewable share (2B) | ELFI + energy mix + policy + controls |
| 3 | Determinants of demand | Energy consumption (log) | GDP + immigration + climate + structure |
| 4 | Dynamic transition | Lagged GHG / Renewable | ELFI + lag + controls |
| 5 | Probabilistic (logit) | Binary transition success | ELFI + energy mix + controls |

**Recommended scope per the docx:** Models 1 + 2 core, add Model 3 for depth, include Model 4 OR 5 (not both in main text).

## Dataset Structure (one row per jurisdiction-year)

```
jurisdiction, year, GDP, energy_consumption, electricity_consumption,
immigration, population_growth, urbanization, HDD, industrial_share,
electricity_price, per_capita_income, ghg_intensity, renewable_share,
fossil_share, hydro_share, nuclear_share, ELFI, market_structure,
carbon_pricing, lag_variables, binary_transition_variables
```

Full variable definitions (units, expected signs) are in `.claude/Statistical Model.docx` Table 16 — follow those exactly.

## Current Stage — Data Assembly

Active deliverable: an Excel file for Armagan with **CAGR calculations** on project variables (the 5%/10%/15% scenarios from earlier drafts are explicitly dropped — CAGR only).

Not yet running regressions.

## Tools

- **Python** — primary implementation language (pandas, statsmodels, scikit-learn, etc., once selected)
- **openpyxl** — for Excel export with preserved formulas
- **Claude** — coding assistance, methodology discussion, literature synthesis
- **Jupyter / notebooks** — likely exploration surface

## Data Sources (per docx)

| Source | Provides |
|---|---|
| Statistics Canada | GDP, population, immigration, industrial structure, income |
| **Canada Energy Regulator (CER-REC)** — https://apps.cer-rec.gc.ca/ftrppndc/dflt.aspx?GoCTemplateCulture=en-CA | Energy consumption, electricity generation by source, provincial profiles, renewable/fossil share |
| Environment and Climate Change Canada (ECCC) | GHG emissions, carbon pricing |
| Natural Resources Canada (NRCan) | Energy use, efficiency, regional stats |
| Environment Canada Climate Data | Heating Degree Days (HDD), weather |
| Provincial regulators (IESO, AUC, Hydro-Québec) | Optional province-level depth |

**ELFI** must be constructed manually from the paper's legal analysis — no public source.

## Reference Materials (in `.claude/`)

- `Statistical Model.docx` — **authoritative project brief**: 5 models, dataset structure, variable table, research questions, hypotheses
- `Book1.xlsx` — Ontario wind-energy forecasting example (side reference, *not* the core dataset)

## Scope Boundaries

**In scope (current phase):**
- Assembling the core dataset from CER-REC and other listed sources
- CAGR calculations on project variables (Excel deliverable for Armagan)
- Variable definition alignment with docx Table 16

**Out of scope (defer):**
- 5%/10%/15% growth scenarios (explicitly dropped by Armagan)
- Running Models 1–5 regressions (that comes after dataset is complete)
- Dashboards / visualizations for external audiences
- Full model training before dataset is validated

## Working Agreement with Claude

- **Stay in the planning lane** until methodology is decided — don't jump to implementation.
- Prefer **explaining tradeoffs** (e.g., OLS vs. GLM vs. time-series) over picking silently.
- When suggesting libraries or techniques, **cite why** they fit energy consumption data specifically (seasonality, heteroscedasticity, panel structure, etc.).
- Check CER-REC data shape before recommending methods that assume a particular structure.
- Update this file as decisions solidify (methodology chosen, variables locked in, phase transitions).

## Workflow & Tooling Preferences

This is a **learning-oriented** project — not just "get the code written." Workflow matters.

### Output style: **Explanatory mode**
- Use the `★ Insight ─────` block format **before and after writing code** to teach the *why* behind choices.
- Focus insights on **project-specific** reasoning (why this method for energy data, why this variable structure) rather than generic programming tips.
- Longer explanations are fine when they build understanding — brevity is not the goal here.

### Skill framework: **Superpowers (`using-superpowers`)**
- Before any non-trivial action, **check if a skill applies** and invoke it via the `Skill` tool. A 1% chance of fit = invoke.
- **Process skills first** (brainstorming, debugging, TDD) — they shape how to approach the task.
- Expected triggers for this project:
  - `superpowers:brainstorming` — before picking a methodology or defining the model
  - `superpowers:writing-plans` — when specifying a multi-step analysis or build
  - `superpowers:test-driven-development` — once we move to implementation
  - `superpowers:systematic-debugging` — for any unexpected model behavior
  - `find-docs` / `ctx7` — whenever a Python stats library is referenced (statsmodels, scikit-learn, prophet, pymc, etc.)

### Context anchors
- Re-read this file when scope feels uncertain — it's the source of truth for what's in/out of scope.
- When a decision is made (method chosen, variable locked in), **update this file** rather than letting it drift stale.
