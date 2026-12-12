MK ENTERPRISES BILLING APP — INSTALLABLE PWA

FILES
- index.html: billing software
- manifest.webmanifest: installable app identity
- service-worker.js: app-shell offline caching
- icons/: app icons

PUBLISH
1. Upload all files/folders in this package to the ROOT of a GitHub Pages repository (keep names and folders).
2. Enable GitHub Pages for the repository (Settings > Pages > Deploy from branch > main > /(root)).
3. Open the HTTPS GitHub Pages URL in Chrome on Android or desktop.
4. In Chrome, choose Install app (or menu > Install app / Add to Home screen).

IMPORTANT LIMITATIONS
- This version keeps business data in the browser's local storage on each device. It does NOT sync mobile and computer data.
- Firebase cloud sync, real admin authentication and automated cloud backup are not activated.
- Keep regular JSON backups from Settings & Backup.
- Barcode camera support and barcode label library may require internet/browser support.
- For offline use, the app shell is cached after the first successful online visit; some external services/features still require internet.
- This is a bookkeeping aid, not certified GST filing software. Verify records before filing returns.
