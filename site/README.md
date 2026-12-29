# Senior School Timetabler — Installable Web App (PWA)

A self-contained, installable **Progressive Web App (PWA)** for Grades 10–12 (**ST** STEM & **SS** Social Science streams).

## What's Inside
- `index.html` — The complete timetabling app (all features, Auto-Generate, Backup/Import JSON, CSV, printable teacher HTML downloads).
- `manifest.json` — App metadata and home-screen icon configuration.
- `sw.js` — Service worker for fast loading and offline shell caching after first visit.
- `icon-192.svg` / `icon-512.svg` — App icons.

## How to Run Locally
1. Unzip this folder.
2. Open `index.html` in Chrome, Edge, Safari, or Firefox — or serve it locally with:
   ```bash
   python3 -m http.server 8000
   ```
   and visit `http://localhost:8000`.

## How to Install as an App (Phone / Tablet / Desktop)
Host the unzipped folder on any free HTTPS static host (**Netlify Drop**, **GitHub Pages**, or **Vercel**):
- **Android (Chrome):** Open the site → tap menu (`⋮`) → **Install app** / **Add to Home screen**.
- **iPhone / iPad (Safari):** Open the site → tap **Share** → **Add to Home Screen**.
- **Windows / Mac (Chrome or Edge):** Click the **Install** icon in the right side of the address bar.

## Backing Up Your Timetables
Use the **Backup** button in the top bar to save a `.json` file with all teachers, subjects, bell times, and generated schedules. Use **Import** on any device to restore it.
