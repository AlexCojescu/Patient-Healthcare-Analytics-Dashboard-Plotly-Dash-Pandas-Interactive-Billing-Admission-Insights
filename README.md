# Patient Healthcare Analytics Dashboard

An interactive, single-page **hospital patient analytics** application for exploring admission, demographic, clinical, and billing data. Built with **Plotly Dash 2.x**, **Dash Bootstrap Components**, **Pandas**, and **Plotly Express**, it delivers filter-driven visualizations and KPI summaries over a ~55,500-record synthetic healthcare dataset.

## Overview

This project is a **client-server web dashboard** (Flask-backed Dash runtime) that loads tabular patient data at startup, preprocesses dates and numeric fields in memory, and drives five linked Plotly charts through declarative `@app.callback` handlers. A global **gender filter** propagates to multiple views; additional controls (billing slider, condition dropdown, chart type toggle) enable drill-down without page reloads.

Designed for **healthcare operations**, **revenue cycle**, and **population health** use cases—e.g. spotting admission volume patterns, comparing insurer billing by condition, and profiling age distributions by gender.

## Tech stack

| Layer | Technology |
|-------|------------|
| Runtime | Python 3.12+ |
| Framework | [Plotly Dash](https://dash.plotly.com/) 2.17 |
| UI components | [Dash Bootstrap Components](https://dash-bootstrap-components.opensource.faculty.ai/) 1.6 (Flatly theme) |
| Visualization | Plotly Express 5.24 (`plotly_white` + custom layout theming) |
| Data processing | Pandas 2.2, NumPy 2.1 |
| Server | Flask 3.0 (Dash embedded server) |
| Styling | Custom CSS (`assets/style.css`), Inter (Google Fonts), CSS design tokens |

## Dataset

**Source:** `assets/healthcare.csv` (~55,500 rows, 15 columns)

| Field | Description |
|-------|-------------|
| `Name`, `Age`, `Gender`, `Blood Type` | Patient demographics |
| `Medical Condition` | Primary diagnosis category |
| `Date of Admission`, `Discharge Date` | Stay window (parsed to `datetime`; monthly `YearMonth` derived for trends) |
| `Doctor`, `Hospital`, `Room Number` | Care location & provider |
| `Insurance Provider`, `Billing Amount` | Payer and charges (`Billing Amount` coerced to numeric) |
| `Admission Type`, `Medication`, `Test Results` | Encounter metadata |

## Features

### KPI summary
- **Total patient records** and **mean billing amount** rendered as Bootstrap stat cards at the top of the layout.

### Interactive visualizations
1. **Age distribution** — Histogram (`px.histogram`) with optional gender filter; color-encoded by gender.
2. **Medical condition distribution** — Pie chart (`px.pie`) synced to the gender filter.
3. **Insurance provider comparison** — Grouped bar chart (`px.bar`) of billing by insurer, stacked/colored by medical condition.
4. **Billing amount distribution** — Histogram filtered by gender and an upper-bound **range slider** (quantile-based marks).
5. **Admission trends over time** — Monthly admission counts (`groupby` on `YearMonth`); switchable **line** vs **bar** chart; filterable by medical condition.

### UX & theming
- Responsive **Bootstrap grid** (`dbc.Container`, `dbc.Row`, `dbc.Col`, `dbc.Card`).
- Centralized `style_figure()` helper: transparent backgrounds, slate palette, Inter typography, consistent axes/legend/hover styling.
- Light clinical aesthetic: CSS variables, card shadows, hover states, radial gradient page background.

## Architecture
healthcare_dashbaord/ ├── app.py # Dash app, layout, callbacks, data load ├── requirements.txt # Pinned dependencies └── assets/ ├── healthcare.csv # Patient dataset ├── style.css # Dashboard theme └── style.scss # SCSS source (optional compile path)


**Data flow:** CSV → `load_data()` → in-memory `DataFrame` → callback `Input`s → filtered subset → Plotly figure → `dcc.Graph` `Output`.

**Callbacks:** Five `@app.callback` definitions wire dropdowns, slider, and radio inputs to figure outputs; empty filter results return an empty figure object.

## Quick start

```bash
cd healthcare_dashbaord
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py