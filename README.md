<div align="center">

<h1>🇮🇳 Tripora Bharat</h1>

<h3><strong>AI-Powered Indian Travel Planner, Corridor Route Visualizer &amp; Authoritative INR Budget Engine</strong></h3>

*Plan multi-city journeys across India with 33,000+ curated POIs, zero-repeat multi-day itineraries, real highway/rail/air corridors, and server-verified INR budgeting.*

<p>
  <a href="https://react.dev/">
    <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  </a>
  <a href="https://vite.dev/">
    <img src="https://img.shields.io/badge/Vite-8.2-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 8" />
  </a>
  <a href="https://tailwindcss.com/">
    <img src="https://img.shields.io/badge/Tailwind_CSS-4.3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  </a>
  <a href="https://fastapi.tiangolo.com/">
    <img src="https://img.shields.io/badge/FastAPI-0.110+-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  </a>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+" />
  </a>
  <a href="https://vercel.com/">
    <img src="https://img.shields.io/badge/Deploy-Vercel%20%7C%20Render%20%7C%20Docker-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Deploy" />
  </a>
</p>

> **Cloud-Ready Evolution** of our LDCE × Odoo Hackathon 2026 platform ([`odoo-x-ldce`](https://github.com/yugsuthar208/odoo-x-ldce)), engineered with **33,148 Audiala POIs**, zero-repeat itinerary deduplication, Indian corridor geometry, and serverless Vercel/Render support.

</div>

---

## 📖 Table of Contents

- [✨ Why Tripora Bharat?](#-why-tripora-bharat)
- [🚀 Key Capabilities](#-key-capabilities)
- [🏗️ System Architecture](#️-system-architecture)
- [🔌 API Endpoints](#-api-endpoints)
- [💰 Authoritative INR Budget Engine](#-authoritative-inr-budget-engine)
- [⚙️ Tech Stack](#️-tech-stack)
- [📦 Local Development Setup](#-local-development-setup)
- [☁️ Cloud Deployment (Vercel · Render · Docker)](#️-cloud-deployment-vercel--render--docker)
- [🧪 Seeding &amp; Testing](#-seeding--testing)

---

## ✨ Why Tripora Bharat?

Planning multi-city trips in India usually means jumping between IRCTC, flight aggregators, food blogs, map tabs, and manual expense spreadsheets. **Tripora Bharat** unifies the entire journey into a single **server-state workspace**:

1. **Zero Duplicate Activities:** The **`ItineraryDeduplicator`** guarantees 100% unique landmarks, viewpoints, and dining spots across 14-, 21-, or 30-day itineraries using fuzzy token overlap checks.
2. **33,148+ Curated POIs + Insider Tips:** Combines the **Audiala Open-Data POI index** (`<5 MB` memory footprint) with a curated Indian Destination Knowledge Base (Munnar, Udaipur, Jaipur, Kashmir, Goa, and more) complete with local prices and timing tips.
3. **Real Route Corridor Geometry:** Maps **Indian National Highways**, **Indian Railways track alignments**, and **IATA airport coordinates** directly onto interactive Leaflet maps.
4. **Single-Source-of-Truth INR Math:** Frontend components never compute competing totals—every stay, transit leg, meal, and activity cost is calculated authoritatively by FastAPI in Indian Rupees (`₹`).

---

## 🚀 Key Capabilities

<table>
<tr>
<td width="50%" valign="top">

### 🗺️ Multi-City Workspace &amp; Route Maps
- Unlimited ordered `trip_stops` with day-by-day scheduling
- Interactive **Leaflet** map with real highway, rail, and flight corridors (`routeCorridorData.js` &amp; `geo_registry.py`)
- Smart image resolution (`imageResolver.js`) &amp; city tariff cards

</td>
<td width="50%" valign="top">

### 🤖 AI Planner &amp; Zero-Repeat Engine
- Generates full multi-day trips from origin, budget tier, traveler count, and style
- Hybrid recommender &amp; budget predictor (`app/ml/`) with graceful fallback
- `ItineraryDeduplicator` ensures zero repeated places across long trips

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🚆 Multi-Modal Transit Optimizer
- Compares **Train (Sleeper, 3AC, 2AC, Vande Bharat)**, **Flight (&gt;400 km)**, **Volvo AC Bus**, and **Outstation Cab**
- One-click leg switching (`PATCH /trips/{id}/transit/{leg_id}`) instantly recalculates the trip budget

</td>
<td width="50%" valign="top">

### 🍛 Live Food, Stays &amp; Collaboration
- Live regional food &amp; stay discovery (`GET /places/live-food`, `/places/live-stays`) via BeautifulSoup + DuckDuckGo with offline fallback
- Public shareable itinerary links, expense tracking, JWT auth, &amp; Prometheus metrics

</td>
</tr>
</table>

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend — React 19 + Vite 8 + Tailwind 4"]
        UI["Explore · Trips · TripDetailPage · AI Planner"]
        Map["Leaflet + Corridor Geometry (routeCorridorData.js)"]
        Charts["Recharts Budget Breakdown"]
    end

    subgraph Serverless["Backend — FastAPI + Uvicorn (Vercel / Render / Docker)"]
        API["api/index.py (Vercel ASGI + /tmp SQLite bootstrap)"]
        Routes["Auth · Trips · Transit · Budget · Places · AI Planner"]
        Engines["Audiala 33K POI Index · Destination Knowledge · Itinerary Deduplicator"]
    end

    subgraph Data["Persistence &amp; Telemetry"]
        DB["PostgreSQL (asyncpg) / SQLite (aiosqlite)"]
        Prom["Prometheus Metrics &amp; Audit Logs"]
    end

    UI -->|"Axios REST + Single Read Model"| Routes
    Map --> UI
    Charts --> UI
    API --> Routes
    Routes --> Engines
    Routes --> DB
    Routes --> Prom
```

---

## 🔌 API Endpoints

| Domain | Endpoints | Description |
|---|---|---|
| **Auth** (`/api/v1/auth`) | `POST /auth/signup`, `POST /auth/login` | Registration, bcrypt password hashing &amp; JWT issuance |
| **Trips** (`/api/v1/trips`) | `GET/POST /trips`, `GET/PUT/DELETE /trips/{id}` | Single read-model workspace returning stops, stays, transit, activities &amp; budget |
| **Transit** (`/api/v1/trips/{id}/transit`) | `GET /transit`, `PATCH /transit/{leg_id}` | Multi-modal options &amp; live budget recalculation |
| **Budget** (`/api/v1/trips/{id}/budget`) | `GET /budget`, `PUT /budget` | Authoritative INR breakdown &amp; target limit updates |
| **Places** (`/api/v1/places`) | `GET /places/live-food`, `GET /places/live-stays` | Regional food &amp; stay lookup by `city` and `budget_tier` |
| **AI &amp; Meta** | `/api/v1/ai-planner/*`, `/health`, `/metrics`, `/docs` | AI itinerary generation, health probes, Prometheus &amp; OpenAPI docs |

---

## 💰 Authoritative INR Budget Engine

```text
Total Cost (₹) = Stays + Transit + Activities + Meals + Miscellaneous
  ├── Stays       = Σ (room_night_tariff × nights × ⌈travelers / 2⌉)
  ├── Transit     = Σ (selected_option.total_estimated_cost)
  ├── Activities  = Σ (effective_cost × num_travelers)
  └── Meals       = MEALS_PER_DAY × num_travelers × trip_days
```

| Mode | Class / Tier | Rate Formula |
|---|---|---|
| 🚂 **Train** | Sleeper / 3AC / 2AC / Vande Bharat | `₹2` / `₹4` / `₹6` / `₹7.5` per km |
| ✈️ **Flight** | Economy (&gt;400 km) | `₹4,000` base + `₹5` per km |
| 🚌 **Bus** | Volvo AC Seater / Sleeper | `₹3.5` per km |
| 🚗 **Cab** | Outstation SUV / Sedan | `₹14` per km |

---

## ⚙️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React `19.2`, Vite `8.2`, Tailwind CSS `4.3`, React Router `7`, Axios, Leaflet `1.9` + React-Leaflet `5`, Recharts `3.10`, Framer Motion `13`, Radix UI, Lucide Icons |
| **Backend** | Python `3.11+`, FastAPI `0.110+`, Uvicorn, SQLAlchemy `2.0` (async), Alembic, Pydantic `2`, `python-jose`, `passlib[bcrypt]`, BeautifulSoup4, `httpx` |
| **Data &amp; ML** | PostgreSQL (`asyncpg`) / SQLite (`aiosqlite`), `scikit-learn`, `pandas`, `numpy`, `scipy`, `joblib`, Audiala Open-Data CSV (`33,148` POIs) |
| **Ops &amp; Deploy** | Vercel (`vercel.json` + `api/index.py`), Render (`render.yaml`), Docker (`Dockerfile`), Prometheus Client |

---

## 📦 Local Development Setup

### 1. Backend (FastAPI)

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate  |  Linux/macOS: source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

> Interactive Swagger docs: **`http://localhost:8000/docs`**

### 2. Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

> App runs at **`http://localhost:5173`**

---

## ☁️ Cloud Deployment (Vercel · Render · Docker)

- **Vercel (Full-Stack Monorepo):** Configured via [`vercel.json`](vercel.json) and [`api/index.py`](api/index.py). Builds `frontend/` via `@vercel/static-build` and routes `/api/*`, `/health`, `/docs`, `/openapi.json`, and `/redoc` to FastAPI serverless (automatically copying `globetrotter.db` to `/tmp` when using SQLite).
- **Render (Backend API):** Configured via [`render.yaml`](render.yaml) (`tripora-backend`, Python `3.11.0`, `uvicorn app.main:app`). Set `GEMINI_API_KEY` and `DATABASE_URL` in the Render dashboard.
- **Docker:** Build and run the backend container directly from [`Dockerfile`](Dockerfile):

```bash
docker build -t tripora-bharat-api .
docker run -p 8000:8000 tripora-bharat-api
```

---

## 🧪 Seeding &amp; Testing

```bash
# Seed Indian cities, attractions, cost indices & sample trips
cd backend
python seed_india_complete.py

# Run backend tests
pytest -v

# Run frontend lint & connectivity E2E check
cd ../frontend
npm run lint
node test-connectivity.js
```

---

<div align="center">

**Built by [Yug Suthar (@yugsuthar208)](https://github.com/yugsuthar208) &amp; Team — LDCE × Odoo Hackathon**

</div>
