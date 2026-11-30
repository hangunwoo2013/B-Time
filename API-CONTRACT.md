# B-Time backend API contract (0.5)

> All JSON bodies below are **schema examples only**. Values such as route IDs, coordinates, vehicle IDs, and timestamps are placeholders, not live Busan bus data.

All endpoints below are served by the B-Time backend. They are not direct public data.go.kr endpoints. The backend must keep each service key server-side and normalize provider responses. All API responses use UTF-8 JSON. The backend should return `Cache-Control: no-store` for live positions and prediction responses, and enable CORS for `https://hangunwoo2013.github.io`.

## 1. Search routes
`GET /api/bus/routes?city=busan&query=3008`

Response:
```json
{
  "items": [
    {
      "route_id": "provider-route-id",
      "route_number": "3008",
      "startpoint": "기점명",
      "endpoint": "종점명",
      "route_type": "급행",
      "headway_minutes": 20
    }
  ]
}
```

`route_id` must be the actual provider route ID, not the displayed route number. Return each direction/route variant separately when applicable. `headway_minutes` is optional and must not be converted into invented exact passage times.

## 2. Live route vehicles
`GET /api/bus/routes/{route_id}/live`

Response:
```json
{
  "generated_at": "2026-12-01T10:00:00+09:00",
  "vehicles": [
    {
      "vehicle_id": "provider-vehicle-id",
      "car_number": "70자0000",
      "route_number": "3008",
      "lat": 35.2001,
      "lng": 129.1001,
      "observed_at": "2026-12-01T09:59:45+09:00",
      "speed_kmh": 24.0,
      "bearing": 120
    }
  ]
}
```

Only return actual vehicle coordinates. `observed_at` and `generated_at` must be ISO-8601 timestamps with timezone. If provider GPS time is only a time-of-day value, the backend must safely combine it with the collection date and handle midnight rollover. Do not fabricate vehicle positions.

## 3. Arbitrary-point passage prediction
`POST /api/bus/passage-estimate`

Request:
```json
{
  "route_id": "provider-route-id",
  "route_number": "3008",
  "direction": "기장 방면",
  "target": { "lat": 35.2001, "lng": 129.1001 },
  "requested_at": "2026-12-01T10:00:00+09:00"
}
```

Response:
```json
{
  "prediction": {
    "pass_start": "2026-12-01T10:08:00+09:00",
    "pass_end": "2026-12-01T10:11:00+09:00",
    "type": "gps_prediction",
    "confidence": "medium",
    "generated_at": "2026-12-01T10:00:00+09:00",
    "source_summary": "실시간 차량 GPS + 구간별 통행속도"
  }
}
```

Allowed `type` values:
- `gps_prediction`: estimated from a live vehicle position matched to the selected route geometry and target point.
- `historical_estimate`: estimated from historical/time-of-day segment speeds when live GPS is unavailable.
- `headway_estimate`: only a rough reference based on a headway/operating interval. The UI explicitly labels it as a reference estimate.

The backend must map the selected coordinate onto the actual route polyline and use segment-level distance/time. A single whole-route duration is not enough to estimate an intermediate road point. If the point is not on/near the selected route, return HTTP 422 with a clear error. If no defensible estimate exists, return an empty/unavailable response rather than made-up times. Confidence must account for GPS age, distance to target, speed source, traffic coverage, and prediction horizon.

## 4. Full-day passage windows
`GET /api/bus/passage-timetable?route_id=...&lat=...&lng=...&date=YYYY-MM-DD&direction=...`

Response:
```json
{
  "items": [
    {
      "pass_start": "2026-12-01T10:08:00+09:00",
      "pass_end": "2026-12-01T10:11:00+09:00",
      "type": "historical_estimate",
      "source_summary": "평일 동일 시간대 구간속도 자료"
    }
  ]
}
```

Return zero or more windows. Do not create fake daily timetables by dividing the day by headway. If only headway is available, type each item as `headway_estimate` and make it clear the output is not a confirmed bus schedule.

## Provider mapping notes

### Busan BIMS
The public Busan BIMS API page documents the following relevant operations: bus stop lookup, route lookup by route ID/number, route-stop and live bus position lookup by route ID, and stop arrival information. The route-stop/live response documents fields including `lineId`, `lineno`, `bstopidx`, `nodeid`, `nodekn`, `gpsym`, `lin` (GPS X / longitude), `lat` (GPS Y / latitude), and `carno`. `nodekn` is documented as `0` for an intersection and `3` for a stop. The backend should preserve the ordered route-node sequence and not discard intersection nodes, because arbitrary road-point matching needs more than stop-only geometry.

Official API page: https://www.data.go.kr/data/15092750/openapi.do

### Busan ITS segment speeds
Busan's segment-speed OpenAPI provides current average speed for selected main-road segments and traffic volume. Its documented request requires `serviceKey`, `pageNo`, and `numOfRows`; the public summary identifies the endpoint family as `BusanITSSECT` and operation as `SECTSpd`. The backend must inspect and validate actual provider response fields before assigning a segment speed to route geometry; this contract does not assume undocumented field names.

Official API page: https://www.data.go.kr/data/15121074/openapi.do

## Security and reliability
- Never store data.go.kr service keys in `index.html`, `config.js`, a public GitHub repository, or browser local storage.
- Add server-side request limits and short caching for route metadata; live vehicle positions should be refreshed carefully.
- Reject invalid coordinates, unknown route IDs, timestamps in the future beyond clock tolerance, and stale GPS.
- Log source freshness and provenance so a passage window can be explained.
- The frontend refreshes route live data every 30 seconds while visible; the backend should still rate-limit and cache upstream calls.
