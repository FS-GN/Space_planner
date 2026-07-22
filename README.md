# Nunavut Marine Atlas

An interactive overhead map of Nunavut's commercial fishing waterbodies and community marine
infrastructure, built from Government of Nunavut source documents.

**Live map:** `https://<your-username>.github.io/<your-repo>/`

---

## What's on the map

| Layer | Count | Detail |
|---|---|---|
| Commercial waterbodies | 295 | Schedule V listings with species, mesh size, closed season and quota |
| Communities | 24 | Population, tides, anchorage, navigable season, coast guard, shipping |
| Marine infrastructure sites | 105 | Sealift laydowns, ramps, docks, manifolds, bollards, floating docks |

Total licensed quota across all waterbodies: **1,432,978 kg**

Waterbodies by region — Central Arctic 147, Keewatin 87, Baffin/High Arctic 61.
By species group — sea-run char 121, landlocked char 105, whitefish 58, mixed 7, other 4.

## Features

- Click any marker for the full record in the chart-plotter readout panel (tide levels,
  anchorage bottom/shelter/exposure, description, infrastructure inventory)
- Filter by region, species group, and minimum quota
- Search communities and waterbodies by name or W/B code
- Toggle layers: communities, infrastructure, waterbodies, clustering, 5° graticule
- Three basemaps: built-in vector chart (works with no network), OSM street, Esri satellite
- Marker size scales with quota; colour encodes species group
- Responsive — sidebar collapses to a drawer on phones

## Deploying to GitHub Pages

Everything is static. There is no build step.

### Option A — GitHub web UI

1. Create a new repository (public).
2. **Add file → Upload files**, drag in `index.html`, `README.md`, `.nojekyll`, and the `data/` folder.
3. **Settings → Pages → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, **Save**.
4. Wait ~60 seconds. The URL appears at the top of the Pages settings screen.

### Option B — command line

```bash
git init
git add .
git commit -m "Nunavut Marine Atlas"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

Then enable Pages as in step 3 above. If you prefer Actions-based deployment, the included
`.github/workflows/pages.yml` will publish on every push once you set
**Settings → Pages → Source: GitHub Actions**.

## Offline / self-contained

`index.html` is a single ~447 KB file with Leaflet 1.9.4, Leaflet.markercluster 1.5.3, the full
dataset and a simplified Nunavut coastline all embedded. No CDN, no API keys, no external
requests — open it straight off a USB stick and it works. Only the optional OSM and satellite
basemaps need a network connection; the default vector chart does not.

## Repository contents

```
index.html                        the entire application
data/nunavut-marine-data.json     parsed dataset, reusable on its own
.nojekyll                         tells Pages to serve files as-is
.github/workflows/pages.yml       optional Actions-based deployment
```

## Data sources and attribution

- **Schedule V — Commercial Waterbodies in Nunavut**, listing waterbody codes, coordinates,
  species, mesh size, closed seasons and quotas.
- **Appendix 2 — Community Marine Profiles**, Government of Nunavut, including 2016 and 2021
  populations, marine charts, navigable seasons, tide levels in metres chart datum, anchorage
  conditions, and geolocated marine infrastructure.

Coastline geometry derived from [Natural Earth](https://www.naturalearthdata.com/) 50m land
polygons (public domain), clipped to Nunavut and simplified.

Coordinates were converted from degrees-minutes to decimal degrees. Three source typos were
corrected during parsing: Taloyoak (longitude marked S), Naujaat (85° for 86°), and stray digits
in several species fields. Positions are for orientation only — **not for navigation**. Use
official Canadian Hydrographic Service charts at sea.

Library licences: Leaflet BSD-2-Clause, Leaflet.markercluster MIT.
