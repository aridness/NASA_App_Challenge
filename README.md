# 🔥 IGNIS-PSI — Spacecraft Fire Safety & Partial-g Risk Engine

An end-to-end data-normalization, physics-informed ranking, citation-audited synthesis, and interactive cockpit built for the NASA Space Apps Challenge. It consolidates experimental microgravity ($0g$) combustion records from the **NASA Physical Sciences Informatics (PSI)** repository (`psi.nasa.gov`) with $1g$ Earth reference baselines, ranks empirical analogs for spacecraft and partial-gravity ($1/6g$ Lunar, $3/8g$ Mars) atmospheres, and exports flat CSV boundary tables for downstream fire modeling.

Designed as a deterministic, physics-informed alternative to black-box embedding RAG: retrieval and risk bounding happen in ranker.py over NASA PSI records, while the LLM is restricted to schema-constrained, citation-audited synthesis (with an offline fallback).

> Developed by **Ariele Mairani** · GitHub: `[https://github.com/aridness](https://github.com/aridness)`
> 
> 


**Live Demo:** https://aridness-nasaappchallenge.streamlit.app/ — Streamlit Community Cloud UI (`frontend/app.py`) with no live LLM API key configured; **Generate SI Brief** uses the deterministic offline mock fallback (`is_mock: true`). Free-tier hosting may sleep between visits.

## Screenshots

![Main Cockpit & Manifold](cockpit-manifold.png) — Empirical support manifold, preset selector, and KPI strip.
---

## Architecture Overview

```text
NASA/
├── backend/
│   ├── ranker/
│   │   ├── ranker.py                 # Rational Quadratic + P_O2 ranker & envelope builder
│   │   └── benchmark.py              # Preset P@3 & Leave-One-Out (LOO) concordance suite
│   ├── interpreter.py                # Schema-enforced LLM brief + citation audit + mock fallback
│   ├── main.py                       # FastAPI service layer
│   └── schemas.py                    # Pydantic request/response contracts
├── data/
│   ├── raw/                          # PSI CSV/Excel test matrices & metadata PDFs
│   ├── psi_solid_flammability.json   # Normalized PSI record store (deduplicated by test_id)
│   └── mission_presets.json          # Reference spacecraft atmospheric benchmarks
├── frontend/
│   ├── images/                       # Scenario assets (ISS, Lunar, Mars, stress benchmark)
│   └── app.py                        # Streamlit interactive cockpit & CSV exporter
├── scripts/
│   ├── src_eda/                      # Inspection & PDF/DOCX extraction utilities
│   └── normalize_data.py             # Master ETL & normalization pipeline
├── tests/
│   └── test_api.py                   # FastAPI TestClient verification suite
└── requirements.txt

```

---

## Key Components

* **Data Pipeline (`scripts/normalize_data.py`):** Parses heterogeneous tables across `SAFFIRE-I/II/III`, `BASS`, `BASS-II`, and `ACME-BRE` into a unified schema (`investigation_id`, `test_id`, `scale`, `material`, `thickness_mm`, `o2_percent`, `pressure_psi`, `airflow_cm_s`, `flow_direction`, `outcome`, `flame_spread_rate_mm_s`, `sensors`, `earth_1g_baseline_spread_mm_s`), deduplicating on `test_id`.


* **Physics-Informed Ranker (`backend/ranker/ranker.py`):** Couples oxygen mole fraction and total pressure via $P_{\text{O}_2} = (\text{O}_2\% / 100) \cdot P$, scores proximity with a bounded Rational Quadratic kernel over $\text{O}_2\%$, $P_{\text{O}_2}$, total pressure, airflow, and optional thickness, applies material/flow/fidelity multipliers, and computes a similarity-weighted `habitat_risk_index`.


* **Offline Benchmarks (`backend/ranker/benchmark.py`):** Compares the ranker against a linear L1 baseline across preset $\times$ material `Precision@3` and Leave-One-Out (LOO) sustained-spread concordance (`F1 = 0.827` in the documented benchmark run).


* **Constrained Synthesis & API (`backend/main.py`, `backend/interpreter.py`, `backend/schemas.py`):** Exposes `GET /api/presets`, `GET /api/dataset`, `POST /api/rank`, and `POST /api/interpret`, enforcing Pydantic schemas, checking `cited_test_ids` against the retrieved set, and falling back to `_build_mock_brief` when credentials or live calls are unavailable.


* **Interactive Cockpit & Export (`frontend/app.py`):** Provides preset switching, custom sliders, an empirical support manifold (Plotly), a partial-gravity spread bar, modal source/brief drawers, and CSV export in NASA and SI units.



---

## API Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/presets` | Returns reference mission presets from `data/mission_presets.json`. |
| `GET` | `/api/dataset` | Returns deduplicated PSI records for scatter/manifold views. |
| `POST` | `/api/rank` | Ranks records for a `HabitatTarget` and returns `top_runs`, `habitat_risk_index`, and `bounding_envelope`. |
| `POST` | `/api/interpret` | Generates a citation-audited 3-bullet engineering brief (`InterpretResponse`). |

---

## Setup & Local Execution

```bash
git clone https://github.com/aridness/<NASA_App_Challenge>.git
cd <NASA_App_Challenge>
pip install -r requirements.txt

```

* **ETL normalization:** Run `python scripts/normalize_data.py` (confirm raw input paths under `data/raw/` match your local checkout).


* **Benchmarks & API tests:** Run `python backend/ranker/benchmark.py` and `python -m tests.test_api`.


* **Backend server:** Run `uvicorn backend.main:app --reload --port 8000`.


* **Frontend cockpit:** Run `streamlit run frontend/app.py`.



---

## Methodology & Known Limitations

* **Proxy & literature mappings:** `ACME-BRE` gaseous burner runs are mapped as proxies to solid materials/pressures, `BASS`/`BASS-II` use deterministic sampling (`random_state=42`) with several `null` linear spread rates, and missing `1g` baselines fall back to lookup tables.


* **Live LLM configuration:** `backend/interpreter.py` currently specifies `gemini-3.8-flash` with `thinking_budget=0` and falls back to a deterministic mock brief if unconfigured or rejected by the SDK/endpoint.


* **Envelope & schema consistency:** `frontend/app.py` computes a Top-5-prioritized envelope before calling `generate_si_brief`, caps custom $\text{O}_2$ at `55.0%` (vs. `100.0%` in `HabitatTarget`), and exports `envelope_*` CSV columns; `backend/main.py` currently enables `allow_origins=["*"]`.


* **Repo hygiene:** Keep `.gitignore` updated to exclude `desktop.ini`, local scratch notebooks, caches, and any restricted competition files.
