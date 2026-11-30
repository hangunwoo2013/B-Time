# B-Time 0.3 · GitHub Pages Preview

B-Time is a B-ROUTE Series prototype for planning bus photography timing.

## Included files

- `index.html` — responsive web interface, Leaflet map, ground/air photography modes.
- `config.js` — public configuration placeholders for a future API server and map tile provider.
- `.nojekyll` — disables unnecessary Jekyll processing on GitHub Pages.

## Current prototype features

- One unified map (Leaflet + OpenStreetMap tiles).
- Search for a place or address; select exact points by clicking the map.
- Use the browser's current location (requires permission and a secure context such as GitHub Pages HTTPS).
- Ground and aerial photography modes.
- Separate coordinates for the bus passage point, drone takeoff point, and drone hover point.
- Manual specification input for custom-built drones.
- Frontend request structure for looking up a commercial drone model by the name typed by the user.
- Validation of positive speed/endurance values and an HTTP(S) source URL before accepting a drone lookup result.
- No fabricated bus passage times, drone speeds, or battery-safety verdicts when real data is unavailable.

## Not connected yet

- Busan BIMS real-time bus positions and route geometry.
- Road-segment traffic speed and time-of-day adjustment.
- Prediction of a bus passing an arbitrary point along the road.
- Full-day passage timetable.
- Server-side drone-model search and a verified normal-mode speed/endurance database.
- Complete mission-time and battery-reserve calculation (outbound + waiting + return + safety reserve).
- Airspace and launch/landing safety checks.

The current UI is a functional location-selection prototype, not a live bus prediction service.

## Publish with GitHub Pages

1. Create a **new public repository** named `b-time` in your GitHub account. Do not change or reuse the B-ROUTE repository.
2. Upload the contents of this folder to the repository's root. `index.html` must be at the root, not inside another nested folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then save.
6. The expected project-site address is `https://<github-username>.github.io/b-time/`.

With GitHub Free, GitHub Pages is available for public repositories. GitHub Pages is suitable for this static preview; it is not a backend and must not contain private API keys. Review GitHub Pages usage terms before turning this prototype into a larger public hosted service.

## Public configuration

Edit `config.js` when the backend is ready:

```js
window.BTIME_CONFIG = Object.freeze({
  API_BASE_URL: "https://your-public-api.example.com",
  MAP_TILE_URL: ""
});
```

- `API_BASE_URL` is the public base URL of the backend. Do not put secret tokens or private API keys here.
- `MAP_TILE_URL` can be used to switch tile providers without editing the app logic. Leave it empty to use the default OpenStreetMap tile endpoint.

## Future drone lookup API contract (draft)

`POST /api/drone/lookup`

Request:

```json
{
  "model_name": "DJI Mini 4 Pro",
  "flight_mode": "normal"
}
```

Expected response shape:

```json
{
  "model_name": "DJI Mini 4 Pro",
  "average_normal_speed_kmh": 25.0,
  "max_flight_minutes": 30,
  "source_name": "Manufacturer specification / validated test",
  "source_url": "https://manufacturer.example/specification",
  "confidence": "medium",
  "note": "Maximum speed and average speed are different; actual endurance varies."
}
```

The numbers and URL above are **format examples only**, not verified specifications for that drone. The backend must search and verify a specific model and must not invent missing values. Manufacturer maximum speed must not be passed off as average Normal-mode speed.

## Map and geocoding service notes

- Map library: Leaflet 1.9.4 from unpkg CDN.
- Default tiles: `https://tile.openstreetmap.org/{z}/{x}/{y}.png`.
- Place search: public Nominatim endpoint, one search request per user submission (no autocomplete).
- Visible OpenStreetMap attribution and map-issue link are included.
- The client has a short per-browser cooldown, but that does **not** enforce Nominatim's global application-wide request limit. Before inviting many users, use a suitable geocoding provider or a backend that enforces the provider's limits centrally.
- OpenStreetMap's standard tile service is best-effort, not a guaranteed production map service. Respect its identification, attribution, caching, and no-bulk-download rules; switch to an appropriate provider if usage grows.

## Contact

B-ROUTE Series / B-Time: [broute.site.app@gmail.com](mailto:broute.site.app@gmail.com)
