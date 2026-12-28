# Destinations for excavated soil and C&D waste in Baden-Württemberg

Interactive web map for a GIS site-suitability study by James K. Awelia (December 2026).

**Live map:** https://jaywelo.github.io/bw-soil-destinations/ (DE | EN: add `?lang=en`)

## What the map shows
- **Landfill suitability.** Two scenarios: A with a natural geological barrier, and B with an engineered barrier where karst stays excluded. The method is a weighted overlay of four criteria (barrier, distance to housing, slope, road access) on a 25 m grid, after 12 exclusion criteria have been applied.
- **Candidate areas.** 828 areas of at least 2 ha that are suitable in every run of a ±20 % weight sensitivity test.
- **Truck travel time.** Time to the nearest allowed destination for four material groups (EBV classes), calculated with a cost-distance model on the OSM road network.

This is a screening map, not a planning or permit decision. The thresholds and weights are expert assumptions.

## Files
| Path | Content |
|---|---|
| `index.html` | the page (Leaflet 1.9.4, bundled in `lib/`) |
| `data/*.png` | raster overlays in EPSG:3857; bounds in `data/webmap_meta.json` |
| `data/*.geojson` | candidates, destinations, districts and boundary (WGS84) |
| `summary_EN.pdf`, `summary_DE.pdf` | 2-page summary; full methods report on request: welocourse@gmail.com |

The rasters are generalised for the web: suitability at 50 m (best class per pixel) and travel time at 100 m.

## Sources and licences
- Datenquelle: LGL, www.lgl-bw.de, dl-de/by-2-0 (boundaries, settlements, forest, water)
- © LUBW Landesanstalt für Umwelt Baden-Württemberg (protected areas, landfills). Biotopes and flood zones appear only inside the merged exclusion mask.
- © OpenStreetMap contributors, ODbL 1.0 (roads, quarries). The OSM-derived data in `data/destinations.geojson` is made available under the ODbL.
- Datenquelle: HÜK250 v1.0.3, © BGR & SGD 2019, verändert / modified (GeoNutzV)
- Copernicus DEM GLO-30: © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018, provided under COPERNICUS by the European Union and ESA
- Recycling plants: supplier lists of the regional councils Stuttgart, Karlsruhe, Freiburg and Tübingen (2023)
- Basemap: © OpenStreetMap contributors (tile.openstreetmap.org)
- Leaflet © Vladimir Agafonkin, BSD-2-Clause
