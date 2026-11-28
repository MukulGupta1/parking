# Can I park here? (SF)

Live at **https://www.mukulg.com/parking**

One static page. Shows a "right now" summary (can I park, for how long, what it costs), street sweeping per side of the street, time limits / permit areas, and meter rates
for any spot in San Francisco, straight from DataSF's live APIs. No server.

- Data: DataSF street sweeping (`yhqp-riqs`), parking regulations (`hi6h-neyh`), meters (`8vzz-qzz9`), meter policies with daily rates and time limits (`qq7v-hds4`)
- Address autocomplete: DataSF Enterprise Addressing System (`3mea-di5p`, the city's official address list); Nominatim as a fallback
- Map: OpenStreetMap
- "I parked here" saves the spot in the browser and can download a calendar reminder (.ics).
- Deep link: `?lat=37.76&lon=-122.43&save=1` looks up and saves a spot (for an iPhone Shortcut).

Run locally: `python3 -m http.server` in this folder, open http://localhost:8000.

Hosted with GitHub Pages from `main` (root). MIT licensed.
