# Phandelver & Freestyle D&D 5e — Installable Phone App (PWA)

This folder contains everything needed to install the game as a fullscreen phone app on **Android** or **iOS**, with zero app store fees.

## Fastest Way to Install on Your Phone (2 Minutes)
1. Upload this folder (unzipped) to **Netlify Drop** (`https://app.netlify.com/drop`) or a free **GitHub Pages** repo to get an `https://` link.
2. Open that `https://` link in **Chrome** on Android (or **Safari** on iOS).
3. Tap the browser menu (⋮) -> **Install app** / **Add to Home screen**. It launches fullscreen with the custom icon and works offline for Local DM / Pass-and-Play!

## Optional: Turn Into a Real Android `.apk`
Once you have your `https://` link, paste it into **PWABuilder** (`https://www.pwabuilder.com`) to download a signed Android `.apk`/`.aab` package, or wrap the folder with Capacitor (`npx cap add android`).

## Included Files
- `index.html` — Complete self-contained D&D 5e app (Character Creator, Online Rooms, Human DM Console, Gemini AI DM)
- `manifest.json` — Standalone fullscreen app config & icons
- `sw.js` — Offline service worker cache
- `icon-192.png` / `icon-512.png` — Home screen app icons
