# B-Time 0.5 · Bus API integration layer

- Added bus route search UI and backend route selection flow.
- Added live vehicle marker rendering with coordinate and freshness checks.
- Added 30-second refresh while the page is visible and a route is selected.
- Added passage prediction request flow for an arbitrary map coordinate.
- Added full-day passage windows with explicit GPS / historical-speed / headway labels.
- Kept all live results disabled until a trusted backend is configured. No sample bus times or positions are fabricated.
- Added API request validation and clear error states.

This is a frontend integration layer. A backend must still implement the documented endpoints and securely store official API keys.
