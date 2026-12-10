# VayuSense — Coupled Environmental Intelligence, Spatial Attribution & Compliance Engine

[![Next.js 14](https://img.shields.io/badge/Frontend-Next.js%2014-000000?style=flat-square&logo=nextdotjs)](frontend/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%2B%20Python%203.11%2B-009688?style=flat-square&logo=fastapi)](backend/)
[![PostGIS](https://img.shields.io/badge/Spatial%20DB-PostgreSQL%20%2B%20PostGIS-336791?style=flat-square&logo=postgresql)](frontend/src/lib/schema.sql)
[![CrewAI](https://img.shields.io/badge/Agents-CrewAI%20%2B%20Gemini-6366f1?style=flat-square)](backend/src/agents/crew.py)
[![License - MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

> **Capstone Project (SIH26082 Domain — MoES / NCMRWF):** An end-to-end air quality intelligence, 72-hour weather-coupled PM2.5 forecasting, spatial source attribution, and cryptographically sealed compliance auditing platform covering Delhi NCR and 277 Indian Municipal Corporations across 28 States and Delhi UT.

---

## Table of Contents 

1. [Problem Statement & Executive Overview](#1-problem-statement--executive-overview)
2. [System Architecture Blueprint](#2-system-architecture-blueprint)
3. [Core Implemented Capabilities](#3-core-implemented-capabilities)
4. [Technology Stack](#4-technology-stack)
5. [Repository Structure](#5-repository-structure)
6. [API & Data Contracts](#6-api--data-contracts)
7. [Local Setup & Deployment](#7-local-setup--deployment)
8. [Scientific Scope & Validation Notes](#8-scientific-scope--validation-notes)

---

## 1. Problem Statement & Executive Overview

Urban air-quality management in India faces three operational gaps:
1. **Decoupled Forecasting:** Conventional time-series models ignore aerosol–radiation–boundary-layer feedbacks (`PBL` compression and temperature inversions that trap surface pollutants).
2. **Spatial Attribution Blindness:** Ground CAAQMS stations report point concentrations without correlating wind vectors, H3 spatial neighborhoods, and satellite column observations to nearby industrial zones.
3. **Manual Compliance Latency:** Translating exceedance events into traceable, tamper-evident regulatory audit trails is slow and fragmented.

**VayuSense** addresses all three through a scalable, decoupled polyglot architecture designed for real-time environmental intelligence:
- **Client & BFF Control Plane (`frontend/` — Next.js 14 App Router):** Interactive Mapbox GL JS GIS workspace, Uber H3 spatial visualization, 72-hour forecast comparison UI, SSE live telemetry streaming, Sentinel-5P satellite sync, and SHA-256 audit ledger export.
- **72-Hour Forecast & Atmospheric Diagnostics Microservice (`delhi_pm25_openmeteo_complete 2/` — FastAPI):** Serves persistence, standalone XGBoost, and experimental aerosol-PBL coupled 72-hour PM2.5 trajectories with CPCB AQI mapping and `1000–975 hPa` inversion diagnostics using Open-Meteo weather and CAMS PM2.5 seeds.
- **Spatial AI & Multi-Agent Orchestration Service (`backend/` — FastAPI + CrewAI + PostGIS):** Runs 12-hour weighted Random Forest (40%) + XGBoost (60%) scenario simulations and a 3-agent CrewAI pipeline (`Spatial Air Quality Analyst`, `Industrial Emissions Compliance Auditor`, `Environmental Policy and Mitigation Planner`) backed by Gemini and PostGIS.

---

## 2. System Architecture Blueprint

> For the complete architectural specification — including sequence diagrams, database ER schema, H3/PostGIS spatial pipeline, and deployment topology — see **[SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md)**.

```mermaid
flowchart TB
    subgraph ClientTier ["1. Presentation & Control Plane (Next.js 14 / Vercel)"]
        UI["VayuSense Command Center\n(App Router + React 18 + Tailwind)"]
        Mapbox["Mapbox GL JS Engine\n(277 Municipal Polygons + GIS Layers)"]
        PDF["Client PDF Exporter\n(jsPDF + html2canvas)"]
    end

    subgraph BFFTier ["2. Next.js API Gateway & Streaming Routes"]
        ForecastBFF["/api/forecast/72h & /models\n(CPCB AQI + Validation Contract)"]
        TelemetrySSE["/api/telemetry/stream\n(Server-Sent Events)"]
        SatSync["/api/geospatial/satellite\n(ESA Sentinel-5P Sync)"]
        AuditAPI["/api/audit/log & /export\n(SHA-256 Ledger Sealing)"]
    end

    subgraph DataFeeds ["3. External Meteorological & Satellite Feeds"]
        OpenMeteo["Open-Meteo Weather & CAMS API\n(72h Forecast + 24h PM2.5 Seed)"]
        Copernicus["Copernicus Data Space (CDSE)\n(OAuth2 + Sentinel-5P Process API)"]
    end

    subgraph ComputeTier ["4. Python ML & Agentic Inference Tier (FastAPI)"]
        ForecastSvc["Forecast Microservice (:8000 / Render)\nXGBoost + Experimental Aerosol-PBL Coupling\n+ Inversion Diagnostics"]
        CrewSvc["Spatial AI Backend (backend/src)\nRF + XGBoost Scenario Ensemble (0.4 / 0.6)\n+ CrewAI 3-Agent Pipeline (Gemini 1.5 Pro)"]
    end

    subgraph StorageTier ["5. Spatial Persistence Layer (PostgreSQL + PostGIS)"]
        DB[("PostgreSQL + PostGIS + pgcrypto\n- facilities (GEOMETRY Point 4326)\n- telemetry_logs (Time-Series)\n- audit_ledger (SHA-256 + JSONB)")]
    end

    UI --> Mapbox
    UI --> PDF
    UI --> ForecastBFF
    UI --> TelemetrySSE
    UI --> SatSync
    UI --> AuditAPI

    ForecastBFF -->|"HTTP Proxy (FORECAST_SERVICE_URL)"| ForecastSvc
    ForecastSvc -->|"72h Weather + 24h CAMS Seed"| OpenMeteo
    SatSync -->|"OAuth2 + S5P Catalog/Process"| Copernicus
    UI -->|"Scenario & Crew Requests (/api/v1)"| CrewSvc

    TelemetrySSE -->|"ST_AsGeoJSON + Telemetry SQL"| DB
    AuditAPI -->|"SHA-256 Seal Insert / Read"| DB
    CrewSvc -->|"GeoAlchemy2 / H3 Radius Queries"| DB
```

---

## 3. Core Implemented Capabilities

| Capability | Implementation | Key Files |
| :--- | :--- | :--- |
| **Pan-India Municipal Multitenancy** | Interactive state/corporation switcher covering **277 Municipal Corporations** across **28 States + Delhi UT** with organic boundary polygons and risk grading. | [municipalData.ts](frontend/src/lib/municipalData.ts), [home/page.tsx](frontend/src/app/dashboard/home/page.tsx) |
| **72-Hour Forecast & Coupling Comparison** | Compares Baseline Persistence, Standalone XGBoost, and Experimental Aerosol-PBL Coupled trajectories with Indian CPCB AQI calculation and `1000–975 hPa` inversion indicators. | [forecast/page.tsx](frontend/src/app/dashboard/forecast/page.tsx), [forecast.py](delhi_pm25_openmeteo_complete%202/app/forecast.py) |
| **Real-Time Telemetry Stream (SSE)** | Streams live facility readings joined with PostGIS `ST_AsGeoJSON(geom)` geometry every 2.5 seconds over `text/event-stream`. | [stream/route.js](frontend/src/app/api/telemetry/stream/route.js), [ingest.js](frontend/src/lib/ingest.js) |
| **ESA Sentinel-5P Satellite Pipeline** | Authenticates via CDSE OAuth2 and queries Sentinel-5P catalog/processing endpoints for tropospheric trace-gas layers. | [satellite/route.js](frontend/src/app/api/geospatial/satellite/route.js), [satellite/page.tsx](frontend/src/app/dashboard/geospatial/satellite/page.tsx) |
| **Multi-Agent CrewAI Audit Pipeline** | Sequential 3-agent CrewAI workflow (`Spatial Air Quality Analyst` -> `Industrial Emissions Compliance Auditor` -> `Environmental Policy & Mitigation Planner`) using H3 neighborhoods and PostGIS proximity queries. | [crew.py](backend/src/agents/crew.py), [routes.py](backend/src/api/routes.py) |
| **ML Scenario Sandbox (RF + XGBoost)** | 12-hour autoregressive simulation (`POST /api/v1/predict/scenario`) blending Random Forest (0.4) and XGBoost (0.6) under traffic/industrial emission scalars. | [routes.py](backend/src/api/routes.py), [sandbox-advanced/page.tsx](frontend/src/app/dashboard/ml-ops/sandbox-advanced/page.tsx) |
| **Cryptographic Audit Ledger & PDF Reports** | Computes SHA-256 digests (`crypto.createHash('sha256')`) over timestamp, endpoint, agent, and JSON payload into `audit_ledger`; exports statutory PDFs via `jsPDF`. | [log/route.js](frontend/src/app/api/audit/log/route.js), [generateMunicipalRegistryPdf.ts](frontend/src/lib/generateMunicipalRegistryPdf.ts) |

---

## 4. Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 14.2 (`App Router`), React 18, TypeScript, Tailwind CSS |
| **Geospatial & Mapping** | Mapbox GL JS 3.x, GeoJSON Overlays, Uber H3 (`h3`), PostGIS (`GEOMETRY(Point, 4326)`) |
| **Forecast & ML Services** | Python 3.11+, FastAPI, Uvicorn, XGBoost, scikit-learn (Random Forest), Pandas, NumPy, Joblib |
| **Agentic AI** | CrewAI, `langchain-google-genai` (Gemini 1.5 Pro) |
| **Database & Security** | PostgreSQL + PostGIS + `pgcrypto`, Node `pg` Pool, SHA-256 audit sealing, HTTP security headers |
| **Reporting** | `jsPDF`, `html2canvas` |

---

## 5. Repository Structure

```text
.
├── frontend/                              # Next.js 14 Dashboard + BFF API Routes
│   ├── src/app/dashboard/                 # Control Room, Forecast, Geospatial, ML-Ops, Compliance, Settings
│   ├── src/app/api/                       # /forecast/72h, /forecast/models, /telemetry/stream, /audit/*, /geospatial/satellite
│   ├── src/lib/                           # db.js, schema.sql, seed.js, ingest.js, daemon.js, municipalData.ts
│   └── .env.example                       # Frontend environment variable contract
├── delhi_pm25_openmeteo_complete 2/       # 72h Delhi PM2.5 Forecast Microservice (Render target)
│   └── app/                               # main.py, forecast.py, model_service.py, openmeteo.py, features.py
├── backend/                               # Spatial AI, RF+XGBoost Ensemble & CrewAI Backend
│   ├── src/                               # main.py, config.py, api/routes.py, agents/crew.py, ml/
│   └── .env.example                       # Backend environment variable contract
├── SYSTEM_ARCHITECTURE.md                 # Detailed Capstone System Architecture Blueprint
├── Architecture.md                        # Existing system audit & WRF-Chem target design notes
├── SIH26082_Assessment.md                 # Scientific & requirement readiness assessment
└── package.json                           # Monorepo dev convenience scripts
```

---

## 6. API & Data Contracts

### Next.js BFF Endpoints (`frontend/src/app/api/`)

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/forecast/72h` | Proxies `FORECAST_SERVICE_URL`, computes CPCB PM2.5 AQI, ventilation coefficient, and atmospheric diagnostics. |
| `GET` | `/api/forecast/models` | Strict 72-hour horizon validation endpoint returning hourly series for Delhi NCR coordinates (`lat`/`lon`). |
| `GET` | `/api/telemetry/stream` | Server-Sent Events (`text/event-stream`) streaming latest 50 PostGIS-joined facility telemetry records. |
| `GET` / `POST` | `/api/geospatial/satellite` | Queries Copernicus CDSE Sentinel-5P Catalog & Processing APIs using OAuth2 tokens. |
| `POST` | `/api/audit/log` | Seals compliance actions with SHA-256 hashes into PostgreSQL `audit_ledger`. |
| `GET` | `/api/audit/export` | Exports sealed audit records from `audit_ledger`. |

### Python Forecast & Spatial AI Endpoints

| Service | Endpoint | Purpose |
| :--- | :--- | :--- |
| **Forecast Service** (`delhi_pm25_openmeteo_complete 2`) | `GET /api/health` · `GET /api/model/info` | Service readiness and model metadata. |
| **Forecast Service** | `GET /api/forecast/demo` · `POST /api/forecast/72h` | 72-hour forecast using bundled CSVs or request weather/PM2.5 inputs. |
| **Forecast Service** | `POST /api/forecast/live-auto` · `POST /api/forecast/live-openmeteo` | Live 72h Open-Meteo weather + CAMS/CPCB 24h lag PM2.5 seeding. |
| **Spatial AI Backend** (`backend/src`) | `GET /health` | Confirms RF & XGBoost model registry initialization. |
| **Spatial AI Backend** | `POST /api/v1/predict/scenario` | 12-hour autoregressive RF (0.4) + XGBoost (0.6) mitigation trajectory. |
| **Spatial AI Backend** | `POST /api/v1/agents/analyze` | Executes the 3-agent CrewAI spatial compliance workflow for a target H3 cell. |

---

## 7. Local Setup & Deployment

### 1. Configure Environment Variables

Copy the committed `.env.example` templates into private local env files (ignored by Git):

```bash
cp frontend/.env.example frontend/.env.local
cp backend/.env.example backend/.env
```

- **`frontend/.env.local`**: `NEXT_PUBLIC_MAPBOX_ACCESS_TOKEN`, `COPERNICUS_USERNAME`, `COPERNICUS_PASSWORD`, `COPERNICUS_CLIENT_ID`, `COPERNICUS_TOKEN_URL`, `DATABASE_URL`, `FORECAST_SERVICE_URL`
- **`backend/.env`**: `GEMINI_API_KEY`, `MODEL` (plus optional `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`)

### 2. Initialize PostgreSQL + PostGIS Schema (Optional for DB-backed routes)

```bash
psql "$DATABASE_URL" -f frontend/src/lib/schema.sql
npm run db:seed --prefix frontend
```

### 3. Run the 72-Hour Forecast Microservice (Port `8000`)

```bash
cd "delhi_pm25_openmeteo_complete 2"
./start_linux_mac.sh
```
*(Live hosted service URL: `https://vayusense-du7c.onrender.com`)*

### 4. Run the Next.js Frontend (Port `3000`)

```bash
cd frontend
npm install
npm run dev
```

Open **`http://localhost:3000`** in your browser.

---

## 8. Scientific Scope & Validation Notes

To maintain transparent engineering rigor during capstone evaluation:
- **Coupled Mode Transparency:** In the 72-hour forecast service, `coupled_is_experimental: true` explicitly flags that shortwave dimming and PBL adjustments are heuristic sensitivity transforms layered over a 1-hour-ahead CPCB-trained XGBoost baseline rather than a full prognostic WRF-Chem PDE solver.
- **No Silent Demo Substitution:** When `FORECAST_SERVICE_URL` or Open-Meteo is unreachable, `/api/forecast/models` returns HTTP `503` explicitly rather than silently substituting demonstration data.  
- **Documentation Suite:** See [SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md), [Architecture.md](Architecture.md), [SIH26082_Assessment.md](SIH26082_Assessment.md), and [TEAM_HANDBOOK.md](TEAM_HANDBOOK.md) for deep-dive technical audits and design rationale.
