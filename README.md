# Festivus Barrie — web map

A single-page MapLibre map of Barrie, Ontario. Festivus grievances, feats and miracles are drawn over live City of Barrie open data.

## Deploy to GitHub Pages
1. Create a new public repo (e.g. `festivus-barrie`).
2. Add `index.html` (and this README) to the root and push.
3. Go to Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save.
4. Your map goes live at `https://<your-username>.github.io/festivus-barrie/` within a minute or two.

## Edit
- **Grievances, feats, miracles:** edit the `FESTIVUS` array at the top of the script. Coordinates are `[lng, lat]`. Grievances are numbered automatically.
- **The Pole:** edit `POLE.lnglat`.
- **City layers:** edit `SOURCES`. Each entry is a layer ID from
  `https://gispublic.barrie.ca/arcgis/rest/services/Open_Data/FacilitiesStreets/MapServer`
  (e.g. 37 = Trees, 10 = Road Segment, 9 = Railway). Then add a matching `addSource`/`addLayer` and a checkbox.

## If a city layer says "unavailable"
This means the browser couldn't get the live query (CORS, or the service is down). In that case:
1. Download the layer as GeoJSON from opendata.barrie.ca, or with
   `ogr2ogr -t_srs EPSG:4326 parks.geojson "<layer>/query?where=1=1&outFields=*&f=geojson"`
2. Put it in `/data/parks.geojson` in the repo.
3. In `fetchLayer`, replace the REST call with `fetch('data/parks.geojson').then(r => r.json())`.

## Credits
City data © City of Barrie (provided without warranty). Basemap: OpenFreeMap Positron (© OpenMapTiles, data © OpenStreetMap contributors) — free, no API key. Built with MapLibre GL JS.
