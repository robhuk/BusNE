# BusTracker North East

Installable progressive web app prototype for Newcastle and the wider North East of England.

## Included
- Mobile-first four-tab interface: Live Map, Departures, Routes and Nearby.
- BODS SIRI-VM live vehicle feed integration using the consumer API endpoint (`/api/v1/datafeed/`).
- North East / Tyne and Wear / wider-area map bounds and local filtering of received vehicle positions.
- Vehicle popups, refresh control, 30-second foreground refresh, browser geolocation and nearest-five bus list.
- Local GTFS ZIP import for stop search, route search and scheduled departures.
- Service worker and web app manifest for installation and cached app shell.
- API key saved in browser localStorage on the device; no key is bundled in the ZIP.

## Setup
1. Deploy the ZIP contents to a static HTTPS host (for example GitHub Pages or Cloudflare Pages). Keep `index.html`, `app.js`, `styles.css`, `sw.js`, `manifest.webmanifest` and `icons/` in the site root.
2. Register at https://data.bus-data.dft.gov.uk/ and obtain an API key from https://data.bus-data.dft.gov.uk/account/settings/.
3. Open the app, choose Settings, enter the key and save. The default live feed endpoint is `https://data.bus-data.dft.gov.uk/api/v1/datafeed/`.
4. For route and departure lookup, download a suitable regional GTFS ZIP from BODS and import it in Settings. The app reads `stops.txt`, `routes.txt`, `trips.txt` and `stop_times.txt` locally.
5. Install from the browser's Add to Home Screen / Install App command.

## Important data limitations
- BODS only exposes what operators publish. Live vehicle coverage, destinations and vehicle identifiers vary by operator and feed.
- BODS live positions use SIRI-VM XML. The app filters returned positions to the selected map area. Some feeds may be unavailable to browser JavaScript if cross-origin (CORS) access is not permitted by the service; in that case use a small same-origin proxy (for example a Cloudflare Worker) and set the Live vehicle feed URL to that proxy. Do not expose a shared API key in a public client-side deployment if you need to keep it secret.
- Timetables are separate from live vehicle positions. The app's GTFS import is a local timetable lookup, not a real-time predicted departure engine. The current departure view lists the next scheduled departures from the imported feed; it does not calculate live delay predictions.
- Fares are not yet parsed/displayed. BODS fares are published separately in the UK NeTEx format and require a dedicated NeTEx parser and feed selection workflow.
- The GTFS ZIP is parsed in the current browser session. Re-import it after a browser session restart. The timetable file itself is not uploaded anywhere.
- Offline mode caches the app shell. Live map tiles and live BODS data require connectivity; the map tiles use OpenStreetMap and Leaflet is loaded from public CDNs.

## Attribution
Bus data provided by the Department for Transport Bus Open Data Service (BODS), where available. Map data © OpenStreetMap contributors. This app is independent and is not endorsed by DfT or bus operators.
