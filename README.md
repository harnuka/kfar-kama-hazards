# 🚴 שומר כפר כמא (Kfar Kama Hazards)

A Hebrew RTL, kid-friendly live hazard map and cycling safety demo for **Kfar Kama**, built with plain HTML/CSS/JavaScript, Leaflet, Web Audio API, and Firebase Realtime Database REST sync. No build step or external dependencies required — ready for **GitHub Pages**.

---

## Features

- **3 Kid-Friendly Hazard Types** (with fixed default alert radii):
  - 🐕 **כלב חופשי** (`dog`) — `100 m`
  - 🚗 **רכב מהיר** (`car`) — `150 m`
  - ⚠️ **סכנה כללית** (`general`) — `120 m`
- **Tap-to-Place Reporting**: Open the report sheet and tap/click (or drag the preview marker) anywhere on the map to place a hazard at exact coordinates.
- **3 Real Road-Following Kfar Kama Ride Routes**:
  - `מסלול 1: כיכר המרכז והגן`
  - `מסלול 2: שביל השדות הצפוני`
  - `מסלול 3: סיבוב שכונתי`
  - Smooth `requestAnimationFrame` interpolation along actual OpenStreetMap/OSRM Kfar Kama streets, rendered as a dashed polyline.
- **Per-Hazard Synthesized Web Audio Alerts** (no external MP3s):
  - `dog`: triple synthesized bark burst.
  - `car`: Doppler engine pass-by + double car horn.
  - `general`: calm 4-note two-tone soft chime.
- **Live GPS & KML Export**: Follow real device GPS or export all active hazards to a `.kml` file.
- **Real-Time Sync & Demo Admin Panel**: Polls Firebase Realtime Database via REST (`GET`/`PUT`/`DELETE`) with an automatic Esri → OpenStreetMap tile fallback and a dedicated [admin.html](admin.html) page for live demo resets.

---

## Project Structure

```text
.
├── index.html   # Main kid-friendly map, ride simulator, and hazard reporting UI
├── admin.html   # Demo admin control panel (reset alerts, seed/delete hazards)
└── README.md    # Documentation
```

---

## Deploying to GitHub Pages

1. Push `index.html`, `admin.html`, and `README.md` to your GitHub repository (e.g. `main` branch).
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. After ~1 minute your site will be live at:
   - **Main Map:** `https://<your-username>.github.io/<your-repo>/`
   - **Admin Panel:** `https://<your-username>.github.io/<your-repo>/admin.html`

---

## Using `admin.html` During a Live Demo

You can open `admin.html` directly by URL or by clicking the **⚙️ ניהול** button in the top header of the map:

- **🔔 איפוס התראות לכל המשתמשים** — Writes a new timestamp to `<db>/meta/resetEpoch.json`. Every connected device automatically clears its alerted-hazards list and dismisses `#alert-banner` on its next sync tick (within ~2.5s), so alerts will trigger again on the next ride without reloading the page.
- **🌱 טעינת 3 סכנות דמו** — Resets `<db>/hazards.json` to 3 pre-placed demo hazards (one of each type) along the Kfar Kama routes.
- **🗑️ מחיקת כל הסכנות / הסר** — Deletes all hazards (`DELETE /hazards.json`) or removes a single hazard (`DELETE /hazards/<id>.json`).

> **Note:** `admin.html` is intended for live demos and classroom presentations and has no authentication gate.

---

## Firebase Configuration

Both `index.html` and `admin.html` share the same constant near the top of their `<script>` block:

```js
const FIREBASE_DB_URL = "https://kfar-kama-hazards-default-rtdb.europe-west1.firebasedatabase.app/";
```

- To use your own Firebase Realtime Database, replace `FIREBASE_DB_URL` in both files.
- Leave `FIREBASE_DB_URL = ""` to run in **local-only mode** (no network sync required).
- Expected Realtime Database paths:
  - `/hazards.json` — object of reported hazards keyed by ID
  - `/meta/resetEpoch.json` — numeric timestamp used to reset client alerts
