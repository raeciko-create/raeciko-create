# D&D 5e AI Dungeon Master — Installable Phone App (PWA)

This package includes the latest version of the app (with full subraces, backgrounds, 18 tap-to-roll skills, starting weapon selection, interactive spellbook, all official 5e campaigns, Gemini API auto-discovery/404 self-healing, offline saves, and cross-network multiplayer).

## Install on Android (Chrome)
1. Unzip `dnd5e_phone_app_pwa.zip`.
2. Host the `dnd5e_phone_app` folder on any HTTPS static host (e.g., drag-and-drop the folder to **Netlify Drop** at https://app.netlify.com/drop, or push to **GitHub Pages** / **Cloudflare Pages**).
3. Open the HTTPS link in Chrome on your phone.
4. Tap the Chrome menu (`⋮`) → **Add to Home screen** → **Install** to install it as a standalone app.

## Updating an Existing Install
This build uses service worker cache `dnd5e-ai-dm-v6`. Once you redeploy the folder over your existing host, reopen the installed app (and pull to refresh once if needed) to pull the updated build automatically.
