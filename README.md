<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/claims-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/claims-light.svg" width="100%" alt="Claims and Denials. Claim denial analysis on synthetic healthcare data."></picture>

# Claims Denials Analytics

A healthcare analytics project on denied insurance claims. It generates synthetic claims, stores them in SQLite, trains two models (denial risk and appeal success), and publishes the results as an interactive dashboard.

**[Open the dashboard](https://mohammed-ghanim-siddiqui.github.io/claims-denials-revenue-cycle-analytics/)**

All the default records are synthetic. They are not real patient, provider or payer data. If you use your own data, do not add patient details or confidential information to a public repository.

## What it covers

- Denial rates by payer, plan, reason and service line
- Appeals filed, success rate and amount recovered
- A work list of open denials, ranked by expected recovery
- Underpaid claims compared with contract rates
- Data quality checks, a KPI dictionary and model cards in [`docs`](docs)

## How it works

```mermaid
flowchart LR
    User["User or analyst"] --> CLI["Pipeline CLI"]
    CLI --> Source{"Data source"}
    Source --> Synthetic["Synthetic claims generator"]
    Source --> Custom["Custom claims CSV loader"]
    Synthetic --> Tables["Claim, denial, appeal, payer, provider tables"]
    Custom --> Tables
    Tables --> Warehouse["SQLite warehouse and CSV exports"]
    Tables --> Marts["Analytics marts"]
    Tables --> Models["Denial and appeal ML models"]
    Marts --> Quality["Quality checks"]
    Models --> Quality
    Marts --> Dashboard["Standalone HTML dashboard"]
    Models --> Dashboard
    Quality --> Dashboard
    Dashboard --> Pages["GitHub Pages static app"]
```

## Setup

```bash
git clone https://github.com/MOHAMMED-GHANIM-SIDDIQUI/claims-denials-revenue-cycle-analytics.git
cd claims-denials-revenue-cycle-analytics
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/run_claims_denials_pipeline.py
python scripts/serve_dashboard.py
```

You can also load your own CSV. The expected columns are described in the [custom data guide](docs/custom_data_guide.md).

Run the tests with `python -m pytest`. The dashboard is published to GitHub Pages with GitHub Actions.

## Project structure

```text
claims-denials-revenue-cycle-analytics/
|
|-- README.md
|-- requirements.txt
|-- pyproject.toml
|
|-- src/
|   |-- revenue_cycle_analytics/
|       |-- config.py
|       |-- custom_data.py
|       |-- data_generation.py
|       |-- documentation.py
|       |-- marts.py
|       |-- models.py
|       |-- pipeline.py
|       |-- quality.py
|       |-- reporting.py
|       |-- warehouse.py
|
|-- scripts/
|   |-- run_claims_denials_pipeline.py
|   |-- serve_dashboard.py
|   |-- build_static_site.py
|   |-- render_blueprints_to_pdf.mjs
|
|-- tests/
|   |-- test_pipeline.py
|
|-- sql/
|   |-- 05_marts/
|       |-- claims_denials_marts.sql
|
|-- docs/
|   |-- custom_data_guide.md
|   |-- dashboard_spec.md
|   |-- data_dictionary.md
|   |-- data_sources.md
|   |-- github_publication_checklist.md
|   |-- kpi_dictionary.md
|   |-- model_cards.md
|   |-- simulation_methodology.md
|
|-- data/
|   |-- raw/
|       |-- custom_claims_template.csv
|
|-- reports/
|   |-- pdf/
|
|-- .github/
|   |-- workflows/
|       |-- deploy-pages.yml
```

## Tools

Python, pandas, scikit-learn, SQLite, Plotly, pytest, GitHub Actions
