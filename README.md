# D&D 5e AI & Human DM Table — Installable Phone App (PWA)

## Quick Install on Android or iOS (Free, No App Store Needed)
1. Unzip this folder.
2. Drag the unzipped `dnd5e_phone_app` folder onto **Netlify Drop** (`https://app.netlify.com/drop`) or publish it on **GitHub Pages** to get an `https://` URL.
3. Open that `https://` URL in **Chrome** (Android) or **Safari** (iOS).
4. Tap **Install app** / **Add to Home screen** — it opens fullscreen with its own home screen icon and caches the app shell for offline play.

## Optional: Package as a Standalone Android `.apk`
Paste your hosted `https://` URL into **PWABuilder** (`https://www.pwabuilder.com`) to generate an Android `.apk`/`.aab`, or wrap the folder locally with Capacitor (`npx cap add android`).

## What's Inside
- `index.html` — Full D&D 5e app (11 official campaigns + custom official campaign selector, PHB 5e Character Creator, Cross-Network Online Rooms via WebRTC/TURN/HTTPS Relay, Human DM Console, Chat Turn Indicators, and Offline Session Saves with `.json` export/import)
- `manifest.json` — Standalone fullscreen mobile app manifest
- `sw.js` — Offline service worker
- `icon-192.png` & `icon-512.png` — App launcher icons
