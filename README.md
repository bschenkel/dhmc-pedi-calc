# DHMC Pedi Anesthesia Dosing Calculator

A pediatric anesthesia drug dosing calculator for DHMC residents. Enter a
patient weight in kg and get the exact volume in mL to draw up for each drug,
based on our institutional concentrations.

Works offline once opened. Can be added to your phone's home screen to look and
feel like a native app.

---

## Using it

**On your phone:**
1. Visit the URL (something like `https://your-username.github.io/dhmc-pedi-calc/`).
2. Add it to your home screen so it behaves like an app:

   **iOS (Safari):** Share button → *Add to Home Screen*.

   **Android (Chrome):** Menu (⋮) → *Install app* or *Add to Home screen*.

3. Open it once while online — after that, it works fully offline.

---

## Files

| File            | Purpose                                   |
| --------------- | ----------------------------------------- |
| `index.html`    | The app itself (React via CDN + inline).  |
| `manifest.json` | PWA manifest (name, icons, theme color).  |
| `sw.js`         | Service worker for offline caching.       |
| `icon-180.png`  | Apple touch icon (iOS home screen).       |
| `icon-192.png`  | PWA icon / favicon.                       |
| `icon-512.png`  | PWA icon (splash screen).                 |

---

## Updating drugs or concentrations

Edit the `EMERGENCY` or `ROUTINE` arrays near the top of `index.html`. Then
bump `CACHE_VERSION` in `sw.js` (e.g. `'v1'` → `'v2'`) so users get the new
version instead of the cached old one.

---

## Disclaimer

Calculator aid only. Verify every dose and volume against institutional
guidelines and clinical judgment before administration.
