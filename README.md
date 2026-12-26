# PIIKKY FACE SWAP STUDIO — prototype v0.1

## Included
- Responsive web UI for iPad/iPhone
- Single, Multi (up to 8 manual placements), Compare (original/result)
- Local image processing in browser; no upload endpoint
- PNG export at original dimensions or resized so longest side is 3840 px
- PWA service-worker shell cache for offline reopening after first successful visit

## Important limitations
This is a manual face-placement/compositing prototype, NOT an automatic AI identity face-swap engine. It does not detect facial landmarks, warp geometry, harmonize skin tone, or perform AI 4K enhancement. The feather control is a basic edge blend. A genuine offline AI swap requires bundled, licensed model weights and device-specific performance testing.

## Deploy free with GitHub Pages
1. Create a GitHub account and a new public repository, e.g. `piikky-face-swap-studio`.
2. Upload all files in this folder (`index.html`, `app.js`, `sw.js`, `manifest.webmanifest`) to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for the published HTTPS URL shown in Pages.

## Install on iPad/iPhone
1. Open the published HTTPS URL in Safari while online.
2. Wait for the page to load; reload once so the service worker can cache the app shell.
3. Tap Share → Add to Home Screen → Add.
4. Open the PIIKKY icon once while online. Then test Airplane Mode and reopen it.
5. For later updates, connect to the internet and reload the website.

## Local preview
Open `index.html` on a desktop browser to preview basic editing. Service-worker offline installation requires HTTPS or localhost; opening via `file://` does not install the PWA service worker.
