# B-Time 0.5 · Bus API integration layer

B-Time is a B-ROUTE Series prototype for predicting when buses pass a selected road point for ground or aerial photography.

## Included
- `index.html`: responsive Leaflet interface, route search, bus marker layer, prediction and daily window UI.
- `config.js`: public backend URL and tile URL settings.
- `API-CONTRACT.md`: required backend endpoints and response shapes.
- `.nojekyll`: GitHub Pages helper.

## Current behavior
- Bus route number can be searched through the configured backend.
- User chooses the exact route candidate (route ID and direction labels are shown).
- Vehicle positions are requested from the backend and rendered only when coordinates validate.
- Live freshness is checked using ISO `observed_at` / `generated_at` timestamps; positions older than five minutes are marked stale.
- A selected arbitrary road point is sent to the backend for a passage-time window estimate.
- Daily windows carry an explicit type: GPS prediction, historical segment-speed estimate, or headway estimate. These are not presented as equivalent.
- Selected route live data refreshes every 30 seconds while the page is visible.
- When no backend URL is configured, the interface reports that it is offline and never displays fabricated buses or passage times.

## Deploy on GitHub Pages
Upload the contents of this folder to the root of `hangunwoo2013/B-Time` (not the containing folder). Keep `index.html`, `config.js`, `.nojekyll`, and `API-CONTRACT.md` at repository root. The current Pages address remains `https://hangunwoo2013.github.io/B-Time/`.

Before deploying, check the page and verify the map works on desktop and mobile. This package is not yet connected to a production backend.

## Backend configuration
Set `API_BASE_URL` in `config.js` to the HTTPS backend base URL only after the server is deployed. Never put public data portal service keys or private tokens in this file. The GitHub Pages browser sends requests to the backend; the backend securely stores the keys, calls the official APIs, normalizes XML/JSON responses, and returns the documented JSON shapes.

See `API-CONTRACT.md` for the endpoint contract.

## Important
- GitHub Pages is static hosting and cannot securely store private API keys or execute the backend proxy.
- This package does not calculate predictions locally from route-wide duration. The backend must match the selected coordinate to the actual route geometry and calculate using segment-level data.
- If live GPS or traffic data are stale/unavailable, the backend must lower confidence or return no estimate.
- A headway-derived value is only a reference estimate, not a real bus passage schedule.
