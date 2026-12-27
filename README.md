# Serverless Web GIS — 318K Buenos Aires Parcels

**Live demo:** https://anibalbruno.github.io/caba-webgis-demo/

An interactive, fully serverless Web GIS for the City of Buenos Aires (CABA). It streams **318,046 cadastral parcels** straight from a single static PMTiles v3 archive and combines them with barrio-level spatial statistics, equity indicators and Turf.js geodesic analysis. There is no backend, no tile server and no database, so hosting costs nothing beyond static file storage.

## What you can do in the demo

- Pan and zoom across all 48 barrios of CABA and switch choropleths: AHP suitability score, LISA spatial clusters, Getis-Ord Gi* hot spots and the SEV social-environmental vulnerability index.
- Search barrios by name and filter by LISA cluster or Gi* class; the KPI cards update with the filtered selection.
- Zoom to street level to load individual cadastral parcels from PMTiles, then click a parcel to inspect its SMP cadastral identifier.
- Run Turf.js geodesic buffers (for example 1,500 m around Constitución) and see the buffer area and the barrios it intersects.
- Measure distance and area, switch between light, street and satellite basemaps, and export the filtered barrios (GeoJSON/CSV) or the buffer (GeoJSON).
- Use it on desktop or mobile; the control panel becomes a touch drawer on small screens.

## Architecture

| Component | Detail |
|---|---|
| Map engine | MapLibre GL JS v4 with the `pmtiles` protocol registered client-side |
| Parcel delivery | One PMTiles v3 archive (`data/caba_parcels.pmtiles`, 34,491,834 bytes, z10–z15) read with HTTP `206 Partial Content` byte-range requests, so the browser downloads only the tiles in view |
| Barrio layer | `data/barrios_caba_wgs84.geojson` (RFC 7946, 48 features, EPSG:4326) |
| UI | React 18 + TypeScript + Tailwind CSS + shadcn/ui |
| Spatial analysis | Turf.js geodesic buffers, distance and area |
| Basemaps | Esri raster tiles (Light Gray Canvas, World Street Map, World Imagery), no API key |
| Hosting | GitHub Pages, static files only, 0 backend cost |
| Build | Vite (`base: "./"`), all runtime URLs relative, so the app works at the `/caba-webgis-demo/` subpath |

## Data provenance

- **Cadastral parcels:** open cadastral parcel data published by the Gobierno de la Ciudad de Buenos Aires (GCBA), processed into a Hilbert-sorted GeoParquet and tiled with Tippecanoe into PMTiles v3.
- **Barrios and census indicators:** GCBA barrio boundaries with population, households and unmet basic needs (NBI) from the INDEC 2010 National Census, joined with public green-space metrics and Sentinel-2 L2A NDVI.
- **Derived indicators:** LISA and Getis-Ord Gi* statistics, the SEV vulnerability index and the AHP multi-criteria priority score computed per barrio.

All layers are real open data; nothing in the demo is synthetic.

## Repository contents

This repository holds the production static build served by GitHub Pages:

```
index.html
assets/        compiled JavaScript and CSS
data/          barrios_caba_wgs84.geojson, caba_parcels.pmtiles
.nojekyll      disables Jekyll processing on GitHub Pages
```

---

Built by Anibal Bruno — GIS & Geospatial Engineering.
