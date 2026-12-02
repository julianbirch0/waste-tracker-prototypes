# Google Maps Playground — V00001

Independent technical sandbox for WasteTracker. No framework, build step, customer records or production key required. Do not use real customer addresses in experiments.

## Setup (Windows / Edge or Chrome)

1. Fetch and pull `waste-tracker-prototypes` in GitHub Desktop.
2. Open the `google-maps-prototype` folder.
3. Copy `google-maps-config.example.js` to **`google-maps-config.local.js`** (ensure Windows does not append .txt).
4. Open that local file in a text editor; replace PASTE-YOUR-DEMO-KEY-HERE with your Google Maps Demo Key. Keep the quotes.
5. Open `index.html`, then click **Connect to Google Maps**.
6. If Google rejects the local file origin, serve the folder on localhost: from a terminal in this folder, if Python is installed, run `py -m http.server 8000 --bind 127.0.0.1` and open `http://localhost:8000/`. Ctrl+C stops the server. Do not expose the local server to other devices. If Python is not installed, use an existing local static server.

The local config is excluded by the folder's .gitignore. Never commit it or publish it via GitHub Pages. Browser-based API keys are visible to the browser. Use only your separate Demo Key here; no production credentials. The key is sent only to Google's SDK and is redacted from the in-page diagnostics. The browser console/network inspector can still contain the key; redact screenshots. Do not share the raw config file.

## Experiments

- Map controls: road, satellite, hybrid and terrain; fit/pan/zoom.
- Address lookup: Places Text Search (up to 5 results, explicit plot action).
- Geocoding: client-side Geocoder forward and reverse. The Demo Key explicitly supports Geocoding v4 web service, not necessarily the browser's v3-backed Geocoder. A denial is diagnostic, not a prototype bug. A protected server-side v4 test can be added separately; no direct v4 web-service request from the browser.
- Markers: Advanced Markers with numbered group colours and sizes; click for position.
- Draggable pins: move pins, add coordinates, click map to add, copy coordinate pair.
- Polylines: straight group sequences, change selected stop order.
- Road routes: Routes JavaScript library, fixed ordered group, distance/duration/path. Demo Key lists Compute Routes, but live JS library permission must be tested. Does not optimise, account for HGV restrictions or include stop time. No automatic API requests on drag.
- Styling: map types, hide controls, disable clickable POIs. Cloud styling needs a custom Map ID; DEMO_MAP_ID used by default.
- Clustering: deliberately basic local grid experiment with extra synthetic pins, not an external clustering dependency.

Map rendering and all API calls are real, not mocked. All example stops are invented. Google-derived results remain in memory for this session, no persistence or export. Diagnostics show request/success/error with selected returned fields; not a raw network trace. No automated request loops. Daily quota and API support are determined by Google; the playground has not been tested against your key.

## Reference

- https://developers.google.com/maps/documentation/javascript/demo-key
- https://developers.google.com/maps/documentation/javascript/routes/get-a-route
- https://developers.google.com/maps/documentation/javascript/place-search
- https://developers.google.com/maps/documentation/javascript/advanced-markers/draggable-markers
- https://developers.google.com/maps/documentation/geocoding/quick-reference

## Return to WasteTracker

Review the actual results before integrating into the System Prototype. Return to Round Planning: moving Regular Services across Rounds, weekdays and recurrence periods; preserve independent dated Job/Trip operational changes.

Road route distances are displayed in UK miles; Google’s original distance in metres remains available in diagnostics. Duration remains in minutes.
