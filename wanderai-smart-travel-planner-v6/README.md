# WanderAI — Smart Travel Planner (2026 Aurora Edition)

A zero-build, single-file AI travel planning web application featuring a **2026 Aurora Glassmorphism** interface, full multi-language UI (**Tiếng Việt / English / 繁體中文**), real-time multi-currency conversion (**VND / TWD / JPY / USD**), verified landmark photography (`RealPlaceImageEngine v2`), interactive GPS routing, budget analytics, and an itinerary-aware Google Gemini AI travel guide.

---

## What's New in v6 (Map Reliability & Mobile Fix)

- **Multi-Provider Tile Auto-Failover**: Automatically switches between **CARTO Dark**, **CARTO Light**, **OpenStreetMap**, and **Esri Street** if any tile server is blocked, rate-limited, or times out (5s watchdog), plus a one-tap manual tile-layer switcher button.
- **Tailwind Preflight Protection**: Scoped CSS rules protect `.leaflet-tile-pane img` from Tailwind's `max-width: 100%` reset and enforce explicit map container backgrounds and height.
- **Leaflet CDN Redundancy**: Loads Leaflet 1.9.4 from jsDelivr with automatic fallback to unpkg if the primary CDN is blocked on mobile networks.
- **Multi-Tick Viewport Sync & `ResizeObserver`**: Removes CSS transform animations from `#tab-map`, invokes staged `invalidateSize(true)` + `fitBounds()`, and observes container size changes to eliminate blank/white map canvases.
- **Resilient Coordinate Normalization & Multi-Engine Geocoder**: Normalizes string/swapped `lat`/`lng` values returned by AI providers (Groq, OpenRouter, Gemini, OpenAI) and resolves missing coordinates via **Photon (Komoot)** → **Nominatim OSM** → built-in city center coordinates.
- **Mobile-First Map Layout & Google Maps Handoff**: Places the interactive map above the stop list on small screens and adds an **Open in Google Maps** multi-stop route button.

---

## Key Features

- **2026 Aurora Glassmorphism UI**:
  - Cosmic Dark mode by default with an animated HTML5 Canvas starfield, drifting aurora mesh gradient blobs, frosted glass panels (`backdrop-blur-xl`), mouse-tracking spotlight cards, and shimmer CTA buttons.
  - One-click toggle between **Cosmic Dark** and **Light Glass** themes (automatically syncs Leaflet map tiles and Chart.js colors).
- **Multilingual & Multi-Currency**:
  - Instant UI & itinerary localization across **Tiếng Việt (`VI`)**, **English (`EN`)**, and **Traditional Chinese (`繁中`)**.
  - Live currency conversion across **VND (`₫`)**, **TWD (`NT$`)**, **JPY (`¥`)**, and **USD (`US$`)** for budgets, daily activity cards, doughnut charts, and custom activities.
- **Dual Execution Modes**:
  - **Built-in Demo Mode**: Works offline/out-of-the-box with curated multi-day itineraries for **Đà Nẵng**, **Taipei**, **Taichung**, and **Tokyo**.
  - **Live Google Gemini AI Mode**: Enter your own free Gemini API Key (`gemini-2.5-flash` or `gemini-2.5-pro`) in the browser modal to generate custom itineraries, swap single stops, and chat with a context-aware AI travel guide for any city worldwide.
- **RealPlaceImageEngine v2**:
  - Multi-tier image lookup across Wikipedia (`en`, `vi`, `zh`, `ja`), Wikimedia Commons, and GPS geosearch (`700m` radius) with junk filtering (blocks `.svg`, maps, logos, and low-resolution thumbnails) and a 7-day `localStorage` cache.
- **Interactive GPS Map & Budget Analytics**:
  - **Leaflet.js** numbered pins, route polylines, Haversine distance calculation, and day filters.
  - **Chart.js** interactive doughnut breakdown with editable category allocations and utilization alerts.

---

## Quick Start

1. **Run Locally**:
   Open `index.html` directly in any modern browser, or serve with a static HTTP server:
   ```bash
   npx serve .
   ```
2. **Enable Live Gemini AI (Optional)**:
   Click the **API Key** button in the top-right navbar, paste your Google Gemini API key from [Google AI Studio](https://aistudio.google.com/), test the connection, and save. Your key is stored strictly in your browser's `localStorage`.

---

## Repository Structure

```text
.
├── index.html                    # Complete standalone WanderAI web application
├── README.md                     # Project documentation
├── LICENSE                       # MIT License
├── .gitignore                    # Ignores local secrets, IDE & OS files
└── .github/
    └── workflows/
        └── deploy.yml            # GitHub Actions workflow for GitHub Pages
```

---

## Deploy to GitHub Pages

1. Push this repository to GitHub with `main` as the default branch.
2. Go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to `main` automatically deploys `index.html` via `.github/workflows/deploy.yml`.
