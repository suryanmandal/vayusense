# System Architecture Blueprint — VayuSense

> **Capstone Technical Architecture Document**  
> Covers runtime topology, data ingestion flows, 72-hour forecast & aerosol-feedback mechanics, CrewAI multi-agent orchestration, PostGIS spatial storage schema, and security controls.

---

## 1. Architectural Goals & Design Principles

1. **Separation of Web Control Plane & Numerical/ML Inference:** Browser clients never block on heavy Python ML inference, Open-Meteo upstream calls, or CrewAI LLM reasoning directly; Next.js API routes act as a validating Backend-for-Frontend (BFF) layer.
2. **Spatial Indexing at Multiple Resolutions:** Combines **PostGIS (`EPSG:4326`)** point/polygon geometries for legal facility boundaries with **Uber H3 (Resolution 8)** hexagonal indexing for uniform spatial dispersion neighborhoods.
3. **Scientific Honesty & Provenance:** Every forecast payload preserves source metadata (`weather_source`, `pm_seed_source`, `coupled_is_experimental`, `spatial_scope`) and fails explicitly (`503`) rather than silently masking outages with synthetic outputs.
4. **Tamper-Evident Auditability:** Regulatory actions and agent interventions are hashed with **SHA-256** and persisted to an append-style PostgreSQL `audit_ledger`.

---

## 2. High-Level Layered System Topology

```mermaid
flowchart TB
    subgraph Users ["Clients & Operators"]
        Operator["Municipal Officer / Evaluator\n(Browser)"]
    end

    subgraph Vercel ["Tier 1: Next.js 14 Frontend & BFF (Vercel / :3000)"]
        direction TB
        Pages["App Router Views\n/dashboard/home · /forecast\n/geospatial/* · /ml-ops/* · /compliance"]
        MapEngine["Mapbox GL JS + GeoJSON\n277 Municipal Corps + H3 Overlays"]
        PdfGen["jsPDF + html2canvas\nStatutory Report Builder"]

        subgraph BFF ["API Route Handlers (src/app/api)"]
            R_72h["GET /api/forecast/72h"]
            R_Models["GET /api/forecast/models"]
            R_SSE["GET /api/telemetry/stream"]
            R_Sat["GET/POST /api/geospatial/satellite"]
            R_Audit["POST /api/audit/log & GET /export"]
        end
    end

    subgraph External ["Tier 2: External Earth-Observation & Weather Providers"]
        OpenMeteo["Open-Meteo API\nForecast Weather + CAMS PM2.5"]
        CDSE["Copernicus Data Space (CDSE)\nOAuth2 Token + Sentinel-5P Process API"]
        Gemini["Google Gemini 1.5 Pro API\nLLM Reasoning for CrewAI"]
    end

    subgraph Render ["Tier 3: Python Compute Services (FastAPI)"]
        subgraph ForecastApp ["72h Forecast Microservice (delhi_pm25_openmeteo_complete 2)"]
            OMClient["openmeteo.py\n72h Weather + 24h CAMS Seed"]
            XGBEngine["forecast.py & model_service.py\nXGBoost + Experimental Physics Adjust\n+ Inversion Diagnostics"]
        end

        subgraph SpatialApp ["Spatial AI & Agent Service (backend/src)"]
            ScenarioAPI["POST /api/v1/predict/scenario\nRF (0.4) + XGBoost (0.6) 12h Autoregressive"]
            CrewAPI["POST /api/v1/agents/analyze\nThreadpool CrewAI Execution"]
            CrewAgents["CrewAI Sequential Pipeline\nSpatial Analyst -> Auditor -> Policy Planner"]
        end
    end

    subgraph Supabase ["Tier 4: Spatial Database (PostgreSQL + PostGIS)"]
        PG[("PostgreSQL 15+ / PostGIS / pgcrypto\n- facilities\n- telemetry_logs\n- audit_ledger")]
        Daemon["Ingestion Worker\nfrontend/src/lib/ingest.js & daemon.js"]
    end

    Operator --> Pages
    Pages --> MapEngine
    Pages --> PdfGen
    Pages --> BFF
    Pages -->|"Scenario / Crew REST"| SpatialApp

    R_72h -->|"FORECAST_SERVICE_URL"| ForecastApp
    R_Models -->|"Strict 72h Validation"| ForecastApp
    OMClient --> OpenMeteo
    R_Sat --> CDSE

    R_SSE -->|"Poll every 2.5s (ST_AsGeoJSON)"| PG
    R_Audit -->|"SHA-256 Insert / Query"| PG
    Daemon -->|"Open-Meteo Polling"| OpenMeteo
    Daemon -->|"Write Telemetry"| PG

    CrewAPI --> CrewAgents
    CrewAgents --> Gemini
    CrewAgents -->|"H3 & 5km PostGIS Radius"| PG
    CrewAgents -->|"Mitigation Sim"| ScenarioAPI
```

---

## 3. End-to-End Request & Telemetry Flows

### 3.1 72-Hour Forecast & Atmospheric Diagnostics Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as Operator Browser
    participant UI as /dashboard/forecast
    participant BFF as Next.js /api/forecast/72h
    participant Svc as FastAPI Forecast Service
    participant OM as Open-Meteo + CAMS API

    User->>UI: Select Station / Horizon Mode (Live or Demo)
    UI->>BFF: GET /api/forecast/72h?station=DELHI_ITO
    BFF->>Svc: GET /api/forecast/demo (or POST /api/forecast/live-auto)
    alt Live Auto Mode
        Svc->>OM: Fetch 72h Weather (AT, RH, WS, WD, SR, PBL, T1000, T975)
        OM-->>Svc: 72 hourly meteorological vectors
        Svc->>OM: Fetch past 24h CAMS PM2.5 seed
        OM-->>Svc: 24h PM2.5 lag history
    else Demo / Offline Mode
        Svc->>Svc: Load bundled sample_weather_72h.csv & sample_pm_history_24h.csv
    end
    loop For each forecast hour t = 1..72
        Svc->>Svc: Uncoupled XGBoost baseline prediction
        Svc->>Svc: physics_adjust() dimming & effective PBL if PM2.5 > 150 and SR > 0
        Svc->>Svc: Coupled XGBoost prediction + inversion diagnostics (T975 - T1000)
    end
    Svc-->>BFF: 72-step JSON + source & experimental flags
    BFF->>BFF: Compute CPCB AQI (0-500), category & ventilation coefficient (PBL * WS)
    BFF-->>UI: Normalized 72h telemetry + diagnostics
    UI-->>User: Render Interactive Chart, Map & Playback Slider
```

### 3.2 Autonomous Multi-Agent Attribution & Audit Sealing Flow

```mermaid
sequenceDiagram
    autonumber
    participant UI as Dashboard / Compliance View
    participant API as FastAPI /api/v1/agents/analyze
    participant Crew as CrewAI Sequential Crew
    participant DB as PostgreSQL + PostGIS
    participant Audit as Next.js /api/audit/log

    UI->>API: POST { h3_index, base_pm25 }
    API->>Crew: run_in_threadpool(run_vayu_crew)
    
    Note over Crew: Agent 1 — Spatial Air Quality Analyst
    Crew->>Crew: inspect_hexagon_neighbors(h3_index, ring=1)
    
    Note over Crew: Agent 2 — Industrial Emissions Compliance Auditor
    Crew->>DB: find_facilities_near_hexagon(h3_index, radius=5000m)
    DB-->>Crew: Suspected facilities + categories + compliance status

    Note over Crew: Agent 3 — Environmental Policy & Mitigation Planner
    Crew->>Crew: Simulate BAU (1.0, 1.0) vs Control (0.70 traffic, 0.50 industry) 12h trajectories
    Crew-->>API: Structured Mitigation & Attribution Report
    API-->>UI: 200 OK { h3_index, agent_report }

    UI->>Audit: POST { target_endpoint, triggering_agent, action_payload }
    Audit->>Audit: sha256(timestamp + endpoint + agent + JSON(payload))
    Audit->>DB: INSERT INTO audit_ledger (..., integrity_status='SEALED')
    DB-->>Audit: UUID + crypto_hash
    Audit-->>UI: 201 Created (Sealed Audit Record)
```

---

## 4. Data & Spatial Storage Blueprint

Defined in [`frontend/src/lib/schema.sql`](frontend/src/lib/schema.sql) with PostGIS (`EPSG:4326`) and `pgcrypto` extensions:

```mermaid
erDiagram
    FACILITIES {
        serial id PK
        varchar industry_id UK
        varchar name
        varchar cluster_category
        geometry geom "Point, SRID 4326 (GIST indexed)"
    }

    TELEMETRY_LOGS {
        serial id PK
        integer facility_id FK
        integer aqi_value
        decimal pm25 "6,2"
        decimal pm10 "6,2"
        timestamptz created_at "DESC indexed"
    }

    AUDIT_LEDGER {
        uuid id PK "gen_random_uuid()"
        timestamptz timestamp "DESC indexed"
        varchar target_endpoint
        varchar triggering_agent
        jsonb action_payload
        varchar crypto_hash "SHA-256 (64 hex chars, indexed)"
        varchar integrity_status "Default: SEALED"
    }

    FACILITIES ||--o{ TELEMETRY_LOGS : "emits readings"
```

### Key Spatial & Indexing Decisions
- **`idx_facilities_geom` (`GIST`):** Accelerates spatial proximity queries (`ST_DWithin` / `ST_AsGeoJSON`) when mapping industrial clusters within 5 km of an H3 cell.
- **`idx_telemetry_logs_created_at` (`DESC`):** Keeps the 2.5-second SSE query (`LIMIT 50`) fast without full-table scans.
- **`idx_audit_ledger_crypto_hash`:** Supports fast verification lookups of SHA-256 sealed compliance events.

---

## 5. ML & Physics-Coupled Engine Design

VayuSense separates **two complementary ML engines** cleanly across its backend services:

1. **72-Hour Autoregressive PM2.5 + Atmospheric Coupling (`delhi_pm25_openmeteo_complete 2/app/forecast.py`)**
   - **Inputs:** 24-hour chronological PM2.5 lag history + 72 hourly meteorological rows (`AT`, `RH`, `WS`, `WD`, `SR`, `PBL`, `T1000`, `T975`).
   - **Experimental Aerosol–Radiation Feedback (`physics_adjust`):** When `PM2.5 > 150 µg/m³` and solar radiation `SR > 0`, applies a bounded attenuation factor `factor = max(0.4, 1.0 - PM2.5 / 1000.0)` to shortwave radiation, surface temperature, and boundary-layer height (`PBL`), exposing both `xgboost_pm25` (feedback off) and `coupled_experimental_pm25` (feedback on).
   - **Inversion & Trapping Diagnostics:** Computes `inversion_strength_c = T975 - T1000` (`inversion_active` when `> 0`) and `low_pbl_trapping` (`PBL < 400 m`).
   - **CPCB AQI Mapping (`frontend/src/app/api/forecast/72h/route.ts`):** Converts hourly PM2.5 concentrations into India National AQI (`0–500`) across 6 official categories (*Good* through *Severe*) alongside ventilation coefficient (`PBL_m * WS_ms`).

2. **12-Hour Mitigation Scenario Ensemble (`backend/src/api/routes.py`)**
   - **Ensemble Formula:** `PM2.5_pred = 0.4 * RF(X) + 0.6 * XGB(X)` across 9 engineered features (`pm25_lag_1h`, `pm25_lag_24h`, `wind_speed`, `wind_direction_deg`, `temp_c`, `humidity_pct`, `traffic_density_scalar`, `industrial_emissions_scalar`, `is_winter_inversion`).
   - **Interactive Policy Testing:** Lets operators and CrewAI's `Policy Planner` simulate interventions (e.g., `-30%` traffic density, `-50%` industrial emissions) over a 12-hour horizon.

---

## 6. Deployment & Security Architecture

| Concern | Implemented Control |
| :--- | :--- |
| **Frontend Hosting** | Next.js 14 deployed with `poweredByHeader: false`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy: strict-origin-when-cross-origin` in [`frontend/next.config.mjs`](frontend/next.config.mjs). |
| **Backend Hosting** | FastAPI Forecast service deployed on Render (`https://vayusense-du7c.onrender.com`), bridged by Next.js via server-side `FORECAST_SERVICE_URL`. |
| **Credential Isolation** | Database strings (`DATABASE_URL`), Copernicus OAuth2 secrets (`COPERNICUS_USERNAME`, `COPERNICUS_PASSWORD`), and `GEMINI_API_KEY` are kept in server-side `.env` / `.env.local` files excluded via `.gitignore` and documented in `.env.example` templates. |
| **Database SSL** | `frontend/src/lib/db.js` automatically enables TLS (`ssl: { rejectUnauthorized: false }`) in `NODE_ENV=production` for managed PostgreSQL (Supabase). |
| **Branch Governance** | GitHub `main` branch protected by an active Ruleset requiring Pull Requests, blocking deletions, and blocking force-pushes. |
