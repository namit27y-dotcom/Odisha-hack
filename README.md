# GridGuard AI

**Predictive Maintenance & Risk Prioritization for Distribution Transformers**

[![Python](https://img.shields.io/badge/Python-3.11%2B-193126?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-287B4B?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18.3-193126?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-287B4B?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Status](https://img.shields.io/badge/Dataset-Synthetic%20Demo-E78A32?style=flat-square)](docs/DATA_CONTRACTS.md)

> **Demonstration Notice:** GridGuard AI is a demonstration platform backed exclusively by **synthetic data** (`SYNTHETIC_DEMO_DATA`). Model scores represent relative fleet rankings and are **not** calibrated failure probabilities. This repository is not a live utility SCADA or operational monitoring system.

---

## Introduction & Problem Statement

Electric distribution utilities manage hundreds or thousands of pole-mounted and pad-mounted distribution transformers operating under varying thermal, loading, and environmental stresses. Reactive maintenance after an asset fails causes unplanned outages, emergency dispatch costs, and equipment damage, while fixed-interval inspections spend limited engineering capacity on low-risk units.

**GridGuard AI** demonstrates an end-to-end predictive maintenance workflow: combining historical loading observations, maintenance logs, and asset metadata to rank transformers by relative risk, surface interpretable evidence factors, and support a structured engineer review and maintenance planning lifecycle.

---

## Objectives & Key Features

- **Fleet Risk Ranking**: Scores and ranks every transformer in the fleet (`High` = top 20%, `Medium` = top 50%, `Low` = remaining 50%) using a pre-cutoff ML pipeline.
- **Interpretable Risk Explanations**: Surfaces observed historical signals alongside top positive log-odds feature contributions for each asset, plus explicit `Available` / `Limited` data coverage flags.
- **Stateful Maintenance Workflow**: Tracks maintenance plans through `Pending`, `Approved`, `Scheduled`, `Completed`, and `Deferred` states with reviewer attribution and optimistic concurrency checks (`expected_status`).
- **Fleet Analytics & Model Transparency**: Visualizes risk band distributions, monthly loading trends, maintenance categories, regional counts, and holdout validation metrics.
- **Zero-Database Local Persistence**: Reads and validates five local CSVs and a JSON model report, persisting plan updates atomically via temporary CSV replacement.
- **Full CSV Data Exports**: One-click CSV downloads for transformers, loading history, maintenance history, risk predictions, and maintenance plans.

---

## Dashboard Modules & Routes

The React SPA provides seven primary navigation views and an asset detail route:

| Route | Module | Functionality |
| --- | --- | --- |
| `/` | **Dashboard** (`Overview`) | Editorial hero header, 4 KPI cards (Total Transformers, High Risk, Pending Plans, Average Loading), Risk Distribution donut, Loading Trend chart, System Health status, Top Risk Transformers table, Maintenance Plan Overview donut, and Recent Activity timeline. |
| `/transformers` | **Transformers** (`Inventory`) | Searchable, filterable (risk band, region), sortable (`risk_desc`, `risk_asc`, `id`, `age_desc`), paginated fleet inventory with CSV export. |
| `/transformers/:id` | **Transformer Detail** | Asset profile, risk explanation factors and limitations, linked maintenance plan, dual-series loading history chart/table (average vs. peak loading), and maintenance history log. |
| `/rankings` | **Risk Rankings** | Fleet-wide ranking table ordered by relative risk score with band filtering and predictions CSV export. |
| `/planner` | **Maintenance Planner** | Filterable work queue (`status`, `priority`, `search`) with inline status transitions, reviewer name validation, and plans CSV export. |
| `/analytics` | **Analytics** | Interactive charts and expandable tabular views for monthly loading trend, maintenance activity, maintenance categories, regional distribution, and risk bands. |
| `/model` | **Model Insights** | Model snapshot metadata, holdout validation comparison (`average_precision`, `precision_at_20`, `recall_at_50`, `roc_auc`), and score interpretation rules. |
| `/settings` | **Settings** | Workspace provenance, dataset summary, authentication mode note, and all five CSV export actions. |

---

## Dashboard Visual Preview

No captured UI screenshots are currently committed in this repository. Once running locally, open **`http://127.0.0.1:8000/`** (production FastAPI server) or **`http://127.0.0.1:5173/`** (Vite dev server) to view the dashboard.

The redesigned interface uses a warm ivory and forest-green enterprise palette (`#F7F4EE` canvas, `#FCFAF6` cards, `#193126` sidebar, `#287B4B` primary green, `#A8BEA3` sage), `DM Serif Display` + `Inter` typography, and two bundled electrical infrastructure visuals:
- [`frontend/src/assets/hero-grid.jpg`](frontend/src/assets/hero-grid.jpg) — Transmission tower backdrop in the dashboard hero banner
- [`frontend/src/assets/sidebar-grid.jpg`](frontend/src/assets/sidebar-grid.jpg) — Sidebar infrastructure card above the live system status indicator

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, TypeScript 5.7, Vite 6, React Router 7, Tailwind CSS 3, Recharts 2, Lucide React |
| **Frontend Testing** | Vitest 5, React Testing Library, jsdom |
| **Backend API** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2 |
| **Backend Testing** | pytest, httpx |
| **AI / ML Pipeline** | NumPy, scikit-learn (class-weighted Logistic Regression & prior-rate baseline) |

---

## System Architecture

```mermaid
flowchart TD
    Generator["Synthetic Generator (scripts/synthetic_generator.py)"] --> Histories["Transformer, Loading & Maintenance CSVs"]
    Histories --> Features["Pre-Cutoff Feature Engineering (ai/gridguard_ai)"]
    Features --> Model["Baseline & Logistic Regression Training"]
    Model --> Outputs["Risk Predictions, Maintenance Plans & Model Report"]
    Histories --> Repository["Validated CSV Repository (backend/gridguard)"]
    Outputs --> Repository
    Repository --> API["FastAPI Server (/api/* & /health)"]
    API --> React["React + TypeScript Workspace (frontend/)"]
    React -->|PATCH /api/maintenance-plans/:id| API
    API -->|Atomic CSV Replace| Repository
```

For full architectural details, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Repository Structure

```text
Odisha-hack/
├── ai/                         # ML feature engineering, training, evaluation & explainability package
│   ├── gridguard_ai/
│   └── pyproject.toml
├── backend/                    # FastAPI application, CSV repository, schemas & pytest suite
│   ├── gridguard/
│   │   ├── main.py             # API routes, static dist serving & error handlers
│   │   ├── csv_repository.py   # Dataset validation & atomic CSV persistence
│   │   ├── services.py         # Dashboard, inventory, rankings, analytics & detail views
│   │   └── schemas.py          # Pydantic request & model-report schemas
│   ├── tests/
│   └── pyproject.toml
├── demo_data/                  # Bundled synthetic snapshot (5 CSVs + model_report.json)
├── docs/                       # Detailed technical documentation
│   ├── API_CONTRACTS.md
│   ├── ARCHITECTURE.md
│   ├── DATA_CONTRACTS.md
│   ├── GRIDGUARD_README.md
│   └── VERIFICATION.md
├── frontend/                   # React + TypeScript + Vite + Tailwind SPA
│   ├── src/
│   │   ├── assets/             # Bundled grid photography (hero-grid.jpg, sidebar-grid.jpg)
│   │   ├── api.ts              # Typed API client & query helpers
│   │   ├── App.tsx             # Application shell, sidebar, top bar & routing
│   │   ├── dashboard.tsx       # Enterprise Dashboard overview & charts
│   │   ├── planner.tsx         # Maintenance planner & status transition editor
│   │   ├── reports.tsx         # Analytics, Model Insights & Settings pages
│   │   ├── ui.tsx              # Reusable UI primitives, Recharts wrapper & useLoad hook
│   │   └── App.test.tsx        # Vitest integration tests
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.ts
├── scripts/
│   ├── synthetic_generator.py  # End-to-end synthetic dataset & model artifact generator
│   └── smoke_test.py           # Live HTTP smoke test for API, routes & CSV exports
└── README.md
```

---

## Prerequisites

- **Python**: 3.11 or newer
- **Node.js & npm**: Node.js 20.19+ or 22.12+ (required to build, develop, or test the frontend)

---

## Installation & Execution

### Windows (PowerShell)

1. **Build the frontend** (FastAPI serves `frontend/dist` at `/`):

```powershell
Push-Location .\frontend
npm.cmd ci
npm.cmd run build
Pop-Location
```

2. **Create a Python virtual environment and install the backend**:

```powershell
python -m venv .venv
& .\.venv\Scripts\python.exe -m pip install -e .\backend
```

3. **Start the FastAPI server** (use a single Uvicorn worker with a writable `demo_data/` directory):

```powershell
& .\.venv\Scripts\python.exe -m uvicorn gridguard.main:app --host 127.0.0.1 --port 8000
```

Open **`http://127.0.0.1:8000/`** for the application or **`http://127.0.0.1:8000/docs`** for interactive OpenAPI documentation.

---

### macOS / Linux

1. **Build the frontend**:

```bash
pushd frontend
npm ci
npm run build
popd
```

2. **Create a Python virtual environment and install the backend**:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e ./backend
```

3. **Start the FastAPI server**:

```bash
.venv/bin/python -m uvicorn gridguard.main:app --host 127.0.0.1 --port 8000
```

---

### Frontend Development Mode (Hot Reload)

Leave the FastAPI backend running on port `8000`, then start the Vite dev server from `frontend/`:

```powershell
Set-Location .\frontend
npm.cmd run dev
```

Open **`http://127.0.0.1:5173/`**. Vite proxies `/api` and `/health` requests to `http://127.0.0.1:8000` (configured in [`frontend/vite.config.ts`](frontend/vite.config.ts)).

---

## API Endpoints

All JSON data responses include `source_kind: "synthetic"`. See [docs/API_CONTRACTS.md](docs/API_CONTRACTS.md) for full parameter schemas.

| Method & Path | Description |
| --- | --- |
| `GET /health` | Validates and loads the bundled dataset; returns service health (`503` on dataset error). |
| `GET /api/dashboard` | Fleet totals, risk band counts, plan status counts, average latest loading, top 5 risks, and model snapshot. |
| `GET /api/transformers` | Paginated inventory with `search`, `band`, `region`, and `sort` (`risk_desc`, `risk_asc`, `id`, `age_desc`). |
| `GET /api/transformers/{transformer_id}` | Full transformer profile, loading history, maintenance history, active plan, and limitations. |
| `GET /api/transformers/{transformer_id}/loading` | Dated loading observations (oldest first). |
| `GET /api/transformers/{transformer_id}/maintenance` | Maintenance records (newest first). |
| `GET /api/transformers/{transformer_id}/explanation` | Risk score, observed evidence factors, coverage flag, and limitations. |
| `GET /api/rankings` | Fleet-wide risk rankings with `search`, `band`, and pagination. |
| `GET /api/maintenance-plans` | Maintenance plans in risk-rank order with `search`, `status`, `priority`, and pagination. |
| `PATCH /api/maintenance-plans/{plan_id}` | Updates plan status with `expected_status` concurrency check and `reviewed_by` attribution. |
| `GET /api/analytics` | Monthly loading & maintenance trends, category/region counts, band totals, and model report. |
| `GET /api/model-runs` | Bundled model evaluation report under `items`. |
| `GET /api/settings` | Workspace provenance, available regions, asset count, and model version. |
| `GET /api/export/{dataset_name}` | Downloads CSV for `transformers`, `loading`, `maintenance`, `predictions`, or `plans`. |

#### Allowed Maintenance Status Transitions

| Current Status | Allowed Next Statuses |
| --- | --- |
| `Pending` | `Approved`, `Deferred` |
| `Approved` | `Scheduled`, `Deferred` |
| `Scheduled` | `Completed`, `Deferred` |
| `Deferred` | `Pending` |
| `Completed` | None (workflow complete) |

---

## AI/ML Pipeline & Synthetic Dataset

The bundled snapshot in `demo_data/` contains **150 transformers**, **900 loading observations**, **640 maintenance records**, **150 risk predictions**, **150 maintenance plans**, and **`model_report.json`** (`model_version: demo-csv-v1`, cutoff `2026-06-01`).

- **Feature Engineering**: Extracts asset age, kVA capacity, loading statistics, maintenance event counts, maintenance recency, condition, and observation keywords strictly prior to the cutoff date (`2026-06-01`).
- **Model Selection**: Evaluates a **prior-rate baseline** and a **class-weighted logistic regression** model on an asset-level stratified 75/25 split (112 training / 38 validation assets), selecting based on holdout average precision.
- **Scoring & Banding**: Model scores (`0–1`, displayed as `0–100` in the UI) assign unique contiguous fleet ranks. Top 20% = `High`, top 50% = `Medium`, remainder = `Low`. Missing history uses documented defaults and sets `data_quality: "Limited"`.
- **Regenerating Synthetic Data**:

```powershell
& .\.venv\Scripts\python.exe -m pip install -e .\ai
& .\.venv\Scripts\python.exe -m scripts.synthetic_generator --output-dir .\generated_demo --seed 2027 --count 150
```

*(Stop Uvicorn before targeting `.\demo_data` directly; regeneration resets all maintenance plans to `Pending`.)*

---

## Testing & Verification

### Frontend Tests & Build

```powershell
Push-Location .\frontend
npm.cmd test
npm.cmd run build
Pop-Location
```

- `npm test` runs `node test.mjs` (Vitest 5 with mocked `fetch` and `recharts`).
- `npm run build` runs `tsc --noEmit && vite build --configLoader runner`.

### Backend & AI Tests

```powershell
& .\.venv\Scripts\python.exe -m pip install -e .\ai -e '.\backend[test]'
& .\.venv\Scripts\python.exe -m pytest -q backend/tests
```

### Live Smoke Test

With Uvicorn running on `http://127.0.0.1:8000`:

```powershell
& .\.venv\Scripts\python.exe -m scripts.smoke_test
```

---

## Detailed Documentation

- [Operational & Packaging Guide](docs/GRIDGUARD_README.md)
- [Architecture & Model Details](docs/ARCHITECTURE.md)
- [API Contracts](docs/API_CONTRACTS.md)
- [Synthetic Data Contracts](docs/DATA_CONTRACTS.md)
- [Verification Results & Limits](docs/VERIFICATION.md)

---

## Limitations & Responsible-Use Disclaimer

- **Synthetic Data Only**: All asset IDs, regions, loading percentages, maintenance observations, and failure labels are synthetically generated (`SYNTHETIC_DEMO_DATA`).
- **Not Calibrated Probabilities**: Risk scores are relative ranking outputs from a synthetic demonstration pipeline and must **not** be interpreted as real-world failure probabilities.
- **No Built-in Authentication**: Designed as a local loopback demo with engineer name attribution (`reviewed_by`) on plan updates, without user accounts or multi-user access control.

---

## Contributing

1. Create a feature branch from `main` (do not commit directly to `main`).
2. Keep changes focused and preserve existing API contracts and documentation accuracy.
3. Run `npm test` and `npm run build` in `frontend/` (and `pytest` in `backend/tests` when modifying Python code) before opening a Pull Request.

---

## License

No `LICENSE` file is currently present in this repository. All rights remain with the repository authors unless a license is explicitly added.
