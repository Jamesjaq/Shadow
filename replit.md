# OPENDELTA — Replit Environment

## Project Overview
OPENDELTA (formerly ShadowBroker) is a real-time global open-source intelligence (OSINT) dashboard built for public data transparency. It aggregates live data from dozens of public sources — military/civilian aircraft (ADS-B), ships (AIS), satellites, SIGINT, geopolitical events, weather, and more — displayed on an interactive map.

**Original project:** ShadowBroker by [@bigbodycobain](https://gitlab.com/bigbodycobain)
**Maintainer:** jimmysipenji@gmail.com

## Architecture
- **Frontend**: Next.js 16 (React 19, Tailwind CSS 4, TypeScript) — served on **port 5000**
- **Backend**: Python FastAPI with uvicorn — served on **port 8000**
- All browser `/api/*` requests are proxied through the Next.js catch-all route at `frontend/src/app/api/[...path]/route.ts` to the backend at `http://127.0.0.1:8000`

## Running the App (Replit)
Two workflows are configured:
- **Start application** — `cd frontend && npm run dev` (webview, port 5000)
- **Backend API** — `cd backend && uv run uvicorn main:app --host 0.0.0.0 --port 8000 --timeout-keep-alive 120` (console, port 8000)

Start the **Backend API** first, then **Start application**.

## Package Management
- Frontend: `npm` (package-lock.json in `frontend/`)
- Backend: `uv` / `pyproject.toml` in `backend/` — run `uv sync` to install deps

## Environment Variables / Secrets
See `.env.example` for all variables. Key ones to set for full functionality:
- `ADMIN_KEY` — required to protect admin/mesh endpoints (16+ chars)
- `AIS_API_KEY` — AIS vessel streaming (ships layer)
- `OPENSKY_CLIENT_ID` / `OPENSKY_CLIENT_SECRET` — OpenSky flight data
- `CORS_ORIGINS` — comma-separated extra CORS origins (auto-detected for Replit domains)

Optional:
- `LTA_ACCOUNT_KEY` — Singapore traffic cameras
- `FIRMS_MAP_KEY` — NASA FIRMS fire data
- `ALERTS_IN_UA_TOKEN` — Ukraine air raid alerts

## Replit-Specific Changes Made
1. `frontend/package.json` — `dev` and `start` scripts updated to bind `0.0.0.0:5000`
2. `backend/main.py` — CORS `_build_cors_origins()` now reads `REPLIT_DEV_DOMAIN` and `REPLIT_DOMAINS` env vars to whitelist Replit proxy domains automatically
3. Two Replit workflows configured for frontend (webview) and backend (console)
4. Renamed from ShadowBroker to OPENDELTA — all UI branding updated, README rewritten

## News Feeds
29 curated RSS feeds are stored in `backend/config/news_feeds.json`, including:
- 5 Kenya/Africa feeds (Nation Africa, Capital FM, KBC, Kenyans.co.ke, KNA)
- 24 global feeds (BBC, Al Jazeera, Reuters, AP, DW, and more)

Manage feeds via the admin panel in Settings (requires ADMIN_KEY).

## Known Limitations on Replit
- **Playwright/Chromium**: The Liveuamap scraper uses a headless browser that can't install in Replit's sandboxed environment. This data source is silently skipped; all other data sources work fine.
- **OpenSky**: Requires valid credentials in `OPENSKY_CLIENT_ID` / `OPENSKY_CLIENT_SECRET`

## Disclaimer
All data displayed is publicly available OSINT. This platform is for transparency, research, and press freedom only. No illegal content is included. See README.md for full disclaimer.
