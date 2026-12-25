# 🚴 שומר כפר כמא — תוכנית פיתוח ותיעוד תהליך (Development Plan & Process Reference)

> תיעוד מרוכז של שלבי התכנון, הפרומפטים המרכזיים והשדרוגים של הפרויקט **שומר כפר כמא** — מהתנעה ראשונית ועד אפליקציית דמו חיה המוכנה ל-GitHub Pages.

---

## 🇮🇱 סקירה כללית בעברית (נקודות מרכזיות)

### מטרת הפרויקט
**שומר כפר כמא** היא מפת בטיחות קהילתית וידידותית לילדים (בעברית, RTL) לרוכבי אופניים בכפר כמא. האפליקציה מאפשרת לדווח על סכנות בדרך, לקבל התראות קוליות מותאמות בזמן אמת, להריץ סימולציות רכיבה על כבישים אמיתיים בכפר, ולנהל דמו חי מול מספר מכשירים בו-זמנית — ללא שרת ייעודי וללא צורך בתהליך בנייה (Zero-Build).

### שלבי הפיתוח והשדרוגים העיקריים

1. **שלב 1 — התנעה ואב-טיפוס ראשוני (Kickoff ב-Gemini Online)**
   - יצירת קובץ `index.html` עצמאי עם מפת כפר כמא (`Leaflet`) וגיבוי אוטומטי בין שרתי מפות (`Esri` ← `OpenStreetMap`).
   - חיבור לסנכרון בזמן אמת מול Firebase Realtime Database דרך REST API (כולל מצב מקומי ללא רשת).
   - דיווח סכנות בסיסי (6 קטגוריות + סליידר רדיוס), סימולציית רכיבה פשוטה בקפיצות, התראת צפצוף אחידה, מעקב GPS וייצוא קובץ KML.

2. **שלב 2 — התאמה לילדים, אנימציה חלקה, צלילים ייעודיים ועמוד ניהול**
   - **פישוט ל-3 סוגי סכנות בלבד** עם רדיוס קבוע מראש (ללא סליידר): 🐕 כלב חופשי (`100` מ׳), 🚗 רכב מהיר (`150` מ׳), ⚠️ סכנה כללית (`120` מ׳).
   - **בחירת מיקום בלחיצה על המפה (Tap-to-Place)**: פתיחת חלון הדיווח מאפשרת לחיצה או גרירת סמן תצוגה מקדימה ישירות על המפה.
   - **סימולציית רכיבה חלקה**: מעבר מ-`setInterval` ל-`requestAnimationFrame` עם 3 מסלולים קבועים המוצגים כקו מקווקו.
   - **צלילים מובנים ללא קבצי MP3**: יצירת צליל ייחודי לכל סכנה (נביחה, רכב חולף, צלצול עדין) באמצעות Web Audio API.
   - **עמוד ניהול לדמו חי (`admin.html`)**: כפתור איפוס התראות לכל המכשירים המחוברים, טעינת 3 סכנות דמו בלחיצה, ומחיקת כל הסכנות או סכנה בודדת.

3. **שלב 3 — מסלולים על כבישים אמיתיים, חיזוק האודיו ותיעוד**
   - הצמדת שלושת מסלולי הרכיבה לכבישים אמיתיים בכפר כמא (לפי נתוני OpenStreetMap / OSRM).
   - שיפור צלילי ההתראה כך שיהיו ברורים, חזקים וארוכים יותר (~1.3–1.5 שניות לכל סכנה) כדי להישמע היטב גם מרמקול של טלפון.
   - כתיבת [README.md](README.md) מסודר להעלאה והפעלה ב-GitHub Pages.

4. **שלב 4 — גיוון מסלולים, אימות קהילתי ושיפור חוויית מובייל**
   - **פיזור גאוגרפי של המסלולים**: 3 מסלולים באזורים שונים בכפר (מרכז הכפר והגן, שביל השדות הצפוני, וסיבוב שכונתי בדרום).
   - **אימות או מחיקת סכנה מתוך ההתראה**: בעת קבלת התראה מוצגת שאלה *"האם הסכנה עדיין שם?"* עם כפתורי **✅ עדיין שם** (מאשר ומעדכן מונה) ו-**🧹 כבר לא שם** (מוחק מיד מהמפה ומ-Firebase).
   - **עיצוב מובייל נקי**: החלפת שורת כפתורי המסלול הצפופה בתפריט בחירה (`<select>`) מותאם למסך טלפון ללא חפיפה מעל התפריט התחתון.
   - **כפתור הפעלה/עצירה דינמי**: החלפת מצב הכפתור בין **▶️ הפעל רכיבה** לבין **⏹️ עצור רכיבה**.

---

## 🇬🇧 Technical Development Log & Prompt Reference (English)

### Architecture Overview
- **Zero-Build Static App**: Plain HTML/CSS/JS ([index.html](index.html) + [admin.html](admin.html)), deployable directly from the repository root via **GitHub Pages**.
- **Mapping**: Leaflet `1.9.4` with Esri World Street Map tiles and automatic fallback to OpenStreetMap after tile errors.
- **Realtime Sync**: Firebase Realtime Database REST API (`GET` / `PUT` / `DELETE`) polled every `2.5s` on clients and `3s` on the admin console, with graceful local-only fallback when `FIREBASE_DB_URL` is empty.
- **Audio Engine**: Pure Web Audio API synthesis routed through a `DynamicsCompressorNode` (no external `.mp3` assets), unlocked on the first user gesture (`pointerdown` / `touchstart` / `click` / `keydown`).
- **Routing**: Real Kfar Kama street geometries pre-fetched from OSRM (`overview=full&geometries=geojson`) and embedded as static `[lat, lng]` closed loops — zero runtime routing API calls or rate limits.

---

### Stage-by-Stage Progression & Key Prompts

#### Stage 1 — Project Kickoff & Initial MVP (Gemini Online)
- **Goal**: Rapidly scaffold a working Hebrew RTL cycling hazard map for Kfar Kama (`32.7215, 35.4415`) that runs on GitHub Pages with Firebase REST sync.
- **Delivered**:
  - Single-file `index.html` with Leaflet map, Esri/OSM tile fallback, 6 initial hazard types, radius range slider, discrete `setInterval` route hopping, single `beep()` oscillator, `navigator.geolocation.watchPosition`, and `.kml` export.

#### Stage 2 — Core Demo Refactor (Hazards, Smooth Routes, Per-Hazard Audio, Admin Page)
- **Key Prompt Summary**:
  - Restrict hazards strictly to 3 kid-friendly types (`dog` 100 m, `car` 150 m, `general` 120 m), remove radius slider, and add tap-to-place on the map.
  - Replace discrete route hopping with 3 named Kfar Kama routes, dashed `L.polyline`, and constant-speed `requestAnimationFrame` animation.
  - Replace `beep()` with per-hazard synthesized Web Audio (`playHazardSound(cat)`).
  - Add a dedicated `admin.html` with remote alert reset (`meta/resetEpoch.json`), delete all / delete single hazard, and 3-hazard demo seeding.
- **Technical Implementation**:
  - `CATEGORIES` + `CATEGORY_MAP` enforce default radii (`100`, `150`, `120` m).
  - Map click listener sets `pendingLatLng` while `#report-sheet` is open and renders a draggable `pendingMarker` + dashed `pendingCircle` radius preview.
  - `stepRide(ts)` computes Haversine segment lengths (`distanceMeters`) and linearly interpolates `bikeMarker` using capped `dt = Math.min((ts - rideLastTs) / 1000, 0.1)`.
  - `syncFirebase()` fetches `hazards.json` and `meta/resetEpoch.json` in parallel (`Promise.all`); when `epoch > lastResetEpoch`, clients clear `alertedIds` and dismiss `#alert-banner`.
  - Created [admin.html](admin.html) sharing `FIREBASE_DB_URL` with `PUT /meta/resetEpoch.json`, `PUT /hazards.json` (`DEMO_SEED`), `DELETE /hazards.json`, and `DELETE /hazards/<id>.json`.

#### Stage 3 — Real Road-Snapped Routes, Clearer Audio & GitHub Documentation
- **Key Prompt Summary**:
  - Make simulation rides follow actual Kfar Kama roads, make alert audio clearer and longer per hazard, explain `admin.html` usage, and generate a GitHub `README.md`.
- **Technical Implementation**:
  - Queried OSRM (`router.project-osrm.org/route/v1/driving/...`) to extract dense closed-loop street coordinates and embedded them directly in `ROUTES`.
  - Upgraded `playHazardSound(cat)` with a master `DynamicsCompressorNode` and 1.3–1.5s multi-layered patches:
    - `dog`: 3 dual-oscillator pitch-drop barks (`sawtooth` + `triangle` through sweeping `bandpass`) + filtered noise transients.
    - `car`: 1.45s Doppler engine sweep (`sawtooth` + sub `triangle` through sweeping `lowpass`) + dual-tone major-third car horn (`440 Hz + 554.37 Hz`).
    - `general`: 4-note gentle C5–E5–C5–E5 chime (`sine` fundamental + subtle `triangle` harmonic).
  - Added [README.md](README.md) covering features, GitHub Pages deployment, `admin.html` live-demo workflow, and Firebase setup.

#### Stage 4 — Geographic Route Diversity, Crowdsourced Alert Actions & Mobile UX Polish
- **Key Prompt Summary**:
  - Spread the 3 routes across distinct areas of Kfar Kama instead of clustering in the center.
  - Let notified users confirm a hazard is still there or delete it if gone.
  - Fix overlapping route buttons on phone screens above the bottom menu bar.
  - Toggle the ride simulation button between Play and Stop states.
- **Technical Implementation**:
  - Replaced `ROUTES` with 3 non-overlapping OSRM closed loops across Kfar Kama (`RIDE_SPEED_MPS = 18`):
    - `route-1` (*כיכר המרכז והגן*): `785 m` central village loop.
    - `route-2` (*שביל השדות הצפוני*): `2,945 m` northern/northwestern outer road loop.
    - `route-3` (*סיבוב שכונתי*): `2,680 m` southern/southwestern neighborhood loop.
  - Extended `#alert-banner` with `activeAlertHazardId` tracking and two actions:
    - `confirmAlertHazard()`: increments `confirmCount`, sets `confirmedAt = Date.now()`, and persists via `PUT /hazards/<id>.json`.
    - `deleteAlertHazard()`: removes locally and sends `DELETE /hazards/<id>.json`.
  - Replaced the horizontal button strip with a full-width styled `<select id="route-select">` inside `.bottom-dock`, plus `env(safe-area-inset-bottom)` padding and `minmax(0, 1fr)` grid tracks for narrow viewports.
  - Added `updateRideButton(isPlaying)` to switch `#ride-btn` between `▶️ הפעל רכיבה` and `⏹️ עצור רכיבה`.

---

### Firebase Realtime Database Schema

```json
{
  "hazards": {
    "seed-dog": {
      "id": "seed-dog",
      "cat": "dog",
      "label": "כלב חופשי",
      "emoji": "🐕",
      "lat": 32.7221,
      "lng": 35.4422,
      "radius": 100,
      "confirmCount": 1,
      "confirmedAt": 1766654000000
    }
  },
  "meta": {
    "resetEpoch": 1766654100000
  }
}
```

### Repository Files
- [index.html](index.html) — Main RTL map, hazard reporting, road-following simulator, Web Audio engine, and interactive alerts.
- [admin.html](admin.html) — Demo control panel for live presentations (global alert reset, 3-hazard seed, bulk/single delete).
- [README.md](README.md) — User-facing GitHub README and deployment guide.
- [DEV_PLAN.md](DEV_PLAN.md) — This bilingual development log and technical reference.
