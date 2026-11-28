# Can I park here? (SF)

One static page. Shows street sweeping (per side of the street), time limits / permit areas,
and meters for any spot in San Francisco, straight from DataSF's live APIs. No server.

- Data: DataSF street sweeping (`yhqp-riqs`), parking regulations (`hi6h-neyh`), meters (`8vzz-qzz9`)
- Map + address search: OpenStreetMap / Nominatim
- "I parked here" saves the spot in the browser and can download a calendar reminder (.ics).
- Deep link: `?lat=37.76&lon=-122.43&save=1` looks up and saves a spot (for an iPhone Shortcut).

Run locally: `python3 -m http.server` in this folder, open http://localhost:8000.
