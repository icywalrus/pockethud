# PocketHUD v6.0.0 — Android PWA

This package contains the supplied PocketHUD v5 application, upgraded as a complete static-site PWA.

## Publish to GitHub Pages
1. Create a GitHub repository.
2. Upload **all** files and folders in this ZIP to the repository root. Keep `index.html`, `manifest.webmanifest`, `service-worker.js`, and `icons/` together.
3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.

## Install on Samsung Galaxy A35
1. Open the published HTTPS site in Chrome.
2. Open Chrome's ⋮ menu and choose **Install app** or **Add to Home screen**.
3. Confirm. Launch PocketHUD from the new home-screen icon.

## What's included
- Preserved PocketHUD v5 interface and existing live capture, transcript, cards, lists, history, themes, layouts and settings.
- PWA manifest, icons, service worker, standalone display and offline app-shell caching.
- Version stamp (v6.0.0), connectivity banner and offline-aware Gemini request handling.
- JSON backup/restore and Markdown export. API keys are excluded from exports; restore retains the key already configured on this device.
- IndexedDB recovery mirror alongside existing localStorage data. This improves resilience but is not a substitute for exported backups or cloud sync.
- Diagnostics for browser capabilities, connectivity, secure context, speech recognition, wake lock, service worker and storage.
- Gemini request timeout handling and readable API/network error cards.

## Important limitations and security
- Gemini requires an internet connection. Speech recognition availability depends on Chrome/Android and may require internet.
- The app uses external Tailwind, font and icon CDNs from the original source; the app shell and same-origin files are cached, but external CDN resources may not render fully offline.
- The Gemini API key is entered and stored on this device in browser storage. A static GitHub Pages app cannot keep a key secret from someone who can inspect the browser. Do not use this client-side-key design for a public multi-user app. For sharing, use a backend proxy that protects the key.
- Browser storage can be cleared by Android/Chrome. Export JSON backups regularly.
- The IndexedDB mirror is local to this browser origin and device; it is not cloud backup or cross-device sync.
- The app was syntax-checked and package-validated, but device-specific microphone, wake-lock and PWA installation behavior should be tested on the actual Galaxy A35.

## Backup and restore
Open Settings → Backup & Restore. Export JSON for a full structured backup, or Markdown for a readable record. Import JSON validates the file and asks before replacing current app data. Export before using Clear Data.
