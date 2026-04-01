# OPENDELTA — Public Data Transparency Platform

**OPENDELTA** is a real-time, open-source intelligence (OSINT) dashboard aggregating 12+ live public data sources onto a single interactive map. Track aircraft, ships, satellites, earthquakes, global conflicts, radio signals, weather, and more — all from publicly available feeds.

---

## ⚠️ DISCLAIMER

> **All data displayed by OPENDELTA is publicly available open-source intelligence (OSINT).**
>
> - This platform is built **for transparency, research, journalism, and press freedom only**.
> - No illegal content is included. Every data source is a public third-party provider.
> - To request removal of a specific data source, contact the **original data provider** directly — OPENDELTA does not control upstream data.
> - The maintainer accepts **no responsibility** for the accuracy, completeness, or timeliness of any third-party data displayed.
> - This is **not a surveillance tool**. No individual tracking or PII collection takes place.
> - Use responsibly and in accordance with the laws of your jurisdiction.

---

## Credits & Attribution

OPENDELTA is a fork and Replit deployment of **ShadowBroker**, originally developed by **[@bigbodycobain](https://gitlab.com/bigbodycobain)** on GitLab.

All core architecture, data integrations, InfoNet decentralized mesh protocol, and platform design credit goes to the original developer. This fork renames and redeploys the project under the OPENDELTA identity as a public transparency initiative.

**Original project:** [gitlab.com/bigbodycobain/shadowbroker](https://gitlab.com/bigbodycobain)

**Maintainer contact:** jimmysipenji@gmail.com

---

## Features

| Layer | Source | Notes |
|---|---|---|
| ✈️ Commercial Flights | OpenSky Network | ~5,000+ aircraft (free API key) |
| ✈️ Military Aircraft | ADS-B Exchange | No key required |
| 🛳️ Ships & Vessels | AIS Stream | Free API key |
| 🛰️ Satellites | CelesTrak | 2,000+ orbits, no key |
| 🌋 Earthquakes | USGS | Real-time seismic |
| ⚔️ Global Conflicts | GDELT Project | Event feed, no key |
| 📡 Radio Scanners | OpenMHz / KiwiSDR | SIGINT overlay |
| 🌦️ Weather Radar | RainViewer | Precipitation layer |
| 📺 CCTV Cameras | 12 public sources | 11,000+ cameras |
| 📰 News Feeds | 29 curated RSS feeds | Includes Kenya/Africa focus |
| 📈 Markets | Yahoo Finance | Defense stocks, oil |
| 🚂 Train Tracking | Amtrak / DigiTraffic | US + European rail |
| 🔥 Active Fires | NASA VIIRS / FIRMS | Wildfire layer |
| 🌐 Internet Outages | Georgia Tech IODA | AS-level outages |
| 🔍 Internet Devices | Shodan (optional) | Your own API key |
| 🏔️ Volcanoes | Smithsonian GVP | Holocene volcanoes |
| 💨 Air Quality | OpenAQ | PM2.5 stations |
| 🎣 Fishing Activity | Global Fishing Watch | Vessel events |

---

## Architecture

```
frontend/   Next.js 16 (port 5000)
backend/    FastAPI / Python (port 8000)
```

The frontend proxies all `/api/*` requests to the FastAPI backend via a Next.js catch-all route.
The backend serves data from public APIs with configurable polling intervals.
News feeds are stored in `backend/config/news_feeds.json` (29 curated feeds, editable via the admin panel).

---

## Setup (Replit)

Both workflows are pre-configured:

| Workflow | Command | Port |
|---|---|---|
| `Start application` | `cd frontend && npm run dev` | 5000 (webview) |
| `Backend API` | `cd backend && uv run uvicorn main:app --host 0.0.0.0 --port 8000` | 8000 (console) |

### Required Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `ADMIN_KEY` | Yes (16+ chars) | Admin session authentication for managing news feeds |

Set `ADMIN_KEY` in Replit Secrets before starting.

### Optional API Keys (set in the Settings panel inside the app)

| Key | Source | Required for |
|---|---|---|
| OpenSky Client ID + Secret | [opensky-network.org](https://opensky-network.org) | Commercial/private flight tracking |
| AIS Stream API Key | [aisstream.io](https://aisstream.io) | Live ship/vessel tracking |
| Shodan API Key | [shodan.io](https://shodan.io) | Internet device search overlay |
| Sentinel Hub OAuth | [dataspace.copernicus.eu](https://dataspace.copernicus.eu) | Satellite imagery |

All API keys are stored in **browser-only local storage** and never transmitted to OPENDELTA servers.

---

## InfoNet — Experimental Decentralized Mesh

OPENDELTA includes an experimental decentralized message relay (InfoNet) built on a Wormhole relay layer.

> **This is an open testnet, not a privacy tool.** Messages are obfuscated but **not end-to-end encrypted**. Do not transmit anything sensitive. Treat all channels as open and public.

| Channel | Privacy Status |
|---|---|
| Meshtastic / APRS | PUBLIC — RF transmissions are public by design |
| InfoNet Gate Chat | OBFUSCATED — not E2E encrypted |
| Dead Drop DMs | Strongest current lane — not yet confidently private |

---

## Original ShadowBroker Feature Set

This deployment preserves all original capabilities from ShadowBroker v0.9.6, including:

- **35+ toggleable data layers** across aviation, maritime, space, conflict, environment, infrastructure, and SIGINT
- **5 visual modes:** DEFAULT, SATELLITE, FLIR (thermal), NVG (night vision), CRT (retro terminal)
- **Right-click region dossier** — country profile, head of state, Wikipedia summary, Sentinel-2 satellite photo at 10m resolution
- **Carrier Strike Group tracker** — all 11 US Navy carriers with OSINT-estimated positions
- **GPS jamming detection** — real-time grid analysis of aircraft NAC-P values
- **11,000+ CCTV cameras** across 6 countries
- **Mesh Terminal CLI** — type `help` inside the terminal for commands
- **LOCATE bar** — search by coordinates or place name to fly to any location
- **Global Markets ticker** — live financial indices

For full feature documentation, see the original project: [gitlab.com/bigbodycobain/shadowbroker](https://gitlab.com/bigbodycobain)

---

## Data Sources & Attribution

OPENDELTA aggregates publicly available data from these providers. All rights remain with the original data owners:

- **ADS-B Exchange** — [adsbexchange.com](https://adsbexchange.com)
- **OpenSky Network** — [opensky-network.org](https://opensky-network.org)
- **AIS Stream** — [aisstream.io](https://aisstream.io)
- **CelesTrak** — [celestrak.org](https://celestrak.org)
- **USGS Earthquake Hazards** — [earthquake.usgs.gov](https://earthquake.usgs.gov)
- **GDELT Project** — [gdeltproject.org](https://gdeltproject.org)
- **OpenMHz / KiwiSDR** — [openmhz.com](https://openmhz.com)
- **RainViewer** — [rainviewer.com](https://rainviewer.com)
- **NASA VIIRS / FIRMS** — [firms.modaps.eosdis.nasa.gov](https://firms.modaps.eosdis.nasa.gov)
- **Global Fishing Watch** — [globalfishingwatch.org](https://globalfishingwatch.org)
- **Georgia Tech IODA** — Internet outage monitoring
- **Yahoo Finance** — Market data
- **Nominatim / OpenStreetMap** — Reverse geocoding
- **SatNOGS** — Ground station network
- **Meshtastic / APRS-IS** — Mesh radio positioning
- **Smithsonian Global Volcanism Program** — Volcano data
- **OpenAQ** — Air quality data
- **29 curated RSS news feeds** — Including Nation Africa, Capital FM, KBC, BBC, Al Jazeera, Reuters, AP, DW, and more

---

## License

This project is a fork of ShadowBroker by [@bigbodycobain](https://gitlab.com/bigbodycobain). Refer to the original repository for licensing terms.

---

*Maintained by: jimmysipenji@gmail.com*
