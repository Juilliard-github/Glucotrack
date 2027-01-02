# GlycoMetric (糖動矩陣)

A lightweight, offline-capable Progressive Web App (PWA) for tracking blood glucose, meals, macronutrients, insulin bolus suggestions, exercise energy expenditure, and multi-day CGM-style trends.

## Motivation & Origin

Managing glycemic response alongside structured whole-food meals and daily endurance/resistance training requires more than disconnected notes. Spreadsheets can calculate nutrition well, while glucose logs capture timing—but correlating meal composition, net carbs, insulin-to-carb/correction factors, exercise MET burn, and daily trends in one place is often cumbersome on mobile.

**GlycoMetric** was built to unify daily nutrition logging, bolus estimation (as a calculation aid), activity tracking, and exportable reporting into a single fast local-first web app that can be installed on mobile devices via HTTPS/PWA hosting.

## Key Features

- **Daily Glycemic Matrix (`📊 控糖矩陣`)**: Track breakfast, lunch, dinner, exercise, bedtime basal insulin, and ad-hoc incidents (including hypoglycemia top-ups) by date.
- **Meal & Nutrition Calculator**: Toggle individual food rows on/off, search from a built-in food database (per 100g), and compute grams, carbs, net carbs, protein, fat, and calories automatically.
- **Bolus Estimation Aid**: Calculates suggested rapid-acting units from net carbs, meal/day-type CI settings, target glucose, and estimated ISF (`1800 / TDD`), with configurable rounding.
- **Exercise & MET Table (`🏃 運動 MET`)**: Manage reusable exercise MET values, log duration and distance, and calculate kcal burn using body weight.
- **Food Database (`🥗 食材表`)**: Add, edit, and delete custom food entries stored locally.
- **Charts, AGP & Timeline (`📈 圖表`)**: View Time-in-Range (TIR 70–180 mg/dL, `>180`, `<70`, average), trend/AGP SVG charts across selectable date ranges (1–90 days), and a chronological daily timeline.
- **CSV Import/Export & PDF Print**: Export selected date ranges to CSV, import CSV records while preserving existing local days, and print/save reports as PDF.
- **Settings (`⚙️ 設定`)**: Configure anthropometric inputs (BMR/TDEE), target glucose, rounding mode, and weekday/holiday CI parameters.
- **Local-First Persistence**: Stores databases, templates, settings, and daily logs in `localStorage`.

## Usage Instructions

### 1. Local / Direct HTML Viewing
You can open `index.html` directly in a browser for quick inspection or offline viewing. Note that browsers generally restrict Service Worker registration on non-HTTPS/file/content schemes, so app installation prompts are typically unavailable in that mode.

### 2. GitHub Pages Deployment (Recommended for App Install)
1. Place the PWA bundle files in your repository root (e.g., `index.html`, `manifest.webmanifest`, and `sw.js`).
2. Enable **GitHub Pages** on your repository so it is served over HTTPS (e.g., `https://<user>.github.io/GlucoMetric/`).
3. Ensure relative paths (`./`) are used in `index.html`, `manifest.webmanifest`, and `sw.js` so sub-path routing resolves cleanly.
4. Open the URL in a supported mobile/desktop browser and use **Install app** / **Add to Home Screen**.

### 3. Daily Workflow
1. Select the target date and verify ISF/TDEE indicators.
2. Enter glucose readings, meal items/grams, insulin doses, and optional meal photos (re-uploaded per session).
3. Log exercise rows and bedtime/incident entries; data auto-saves on changes and can also be saved manually via **儲存**.
4. Open **圖表** to inspect TIR, trends, timeline summaries, or export CSV/PDF.

## Expected Benefits

- **Faster Decision Context**: Keeps food macros, insulin context, workouts, and glucose flags in one chronological view.
- **Reproducible Nutrition Accounting**: Row-level toggles and reusable templates reduce repetitive entry errors.
- **Clinician-Ready Summaries**: Standardized CSV exports, TIR metrics, and printable timelines simplify review appointments.
- **Privacy & Low Overhead**: No backend account required; core tracking works locally without server lock-in.

> **Disclaimer**: Bolus suggestions and metabolic estimates are for logging and reference only. Always follow a qualified healthcare provider's prescriptions and clinical guidance.
