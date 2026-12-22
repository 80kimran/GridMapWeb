# GridMapWeb
The BD Grid Map app as a website - the same screen as the Android app. This is the only site; every share link points here.

| File | What it is |
|------|-----------|
| `index.html` | the app: map, converter, profile drawer (sign in / sign up / monitor / live link ...) |
| `view.html` | the page a live-location link opens: `view.html?s=TOKEN` |
| `live-web.js` | browser version of the app's `LiveSync.java` (same Firebase project) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | "Add to Home screen" |
| `.github/workflows/pages.yml` | publishes the site (Settings > Pages > Source: GitHub Actions) |

A browser sends positions only while the page is open with the screen on; for tracking with the screen off use the app.
Firebase rules and set-up notes are in the Android project (`firebase/`, `docs/`).
