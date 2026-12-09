# LifeFlow 2.0

A free installable Progressive Web App (PWA) for tasks, habits, and focus sessions.

## Files
- `index.html` — the app
- `manifest.webmanifest` — install metadata
- `sw.js` — offline caching
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## Publish it for free with GitHub Pages (Android-friendly)
1. Sign in or create a free account at https://github.com
2. Create a new **public** repository named `lifeflow`.
3. Upload all files in this folder to the repository's main/root folder (not inside another folder).
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then Save.
7. Wait for the published website link to appear in Settings → Pages. It will look like `https://YOUR-USERNAME.github.io/lifeflow/`.
8. Open that link in Chrome on Android. Use the browser menu → **Install app** or **Add to Home screen**.
9. Send the same link to friends and family. They can install it too.

## Important privacy note
Tasks and habits are saved in each person's browser storage on that device. They are not synced between devices or shared with other people. Everyone using the link gets their own private LifeFlow data.

## Updating the app
Upload the replacement files to the same repository. The service worker cache version can be changed in `sw.js` if you need to force a fresh offline cache.

## Requirements
PWA installation and service workers require HTTPS or localhost. GitHub Pages provides HTTPS for free. This project does not require paid hosting, a Play Store account, or an account inside LifeFlow.
