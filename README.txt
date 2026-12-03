# CE5 Exploration v2 — PWA-ready package

## What this is
A mobile-first Progressive Web App (PWA) package. It can be installed from a supported Android browser after it is hosted over HTTPS. It is not an APK and is not currently published or hosted.

## Files
- `index.html` — app interface and functionality
- `manifest.webmanifest` — install metadata
- `sw.js` — service worker for offline app-shell caching
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## How to install on Android after hosting
1. Put all files in the same folder on an HTTPS static host.
2. Open the hosted `index.html` URL in Chrome on Android.
3. Open Chrome's three-dot menu and choose **Install app** or **Add to Home screen** (wording varies).
4. Follow the prompt. The app should open in its own app-like window.
5. Open it once while online so the service worker can cache the app shell. Then test offline mode.

## Important: move your version 1 records
The old HTML version and this hosted PWA may have different browser storage origins. In version 1, open the old file in the browser where you used it and choose **Export backup**. Then open the new app, go to **Settings & Data**, and choose **Import backup**. Verify your entries before deleting the old file.

## Privacy
Records are stored in local browser storage on the device and are not encrypted by this app or synced to a cloud account. Exported backups are unencrypted JSON files. Protect your device and backups.

## Current limitations
- No native Android APK.
- No account, cloud sync, or multi-device synchronization.
- Spoken prompts use the browser/device text-to-speech engine; they are not prerecorded audio.
- External source links need internet access.
- Offline caching covers the app shell, not external source websites.
- This app does not identify UAP or verify contact claims.

## Hosting
Any static host that serves HTTPS can host this package (for example, GitHub Pages, Netlify, or Cloudflare Pages). Hosting requires creating an account or using an existing one. Do not upload personal journal backups to a public repository.
