# 🛰️ argos-ndvi

> Field-level NDVI analysis of farm plots from Sentinel-2 L2A imagery: send a plot polygon, get vigor statistics, management zones in hectares and a time series.

![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-REST-009688.svg)
![rasterio](https://img.shields.io/badge/rasterio-COG-4b8bbe.svg)
![STAC](https://img.shields.io/badge/STAC-Earth%20Search-6f42c1.svg)
![Status](https://img.shields.io/badge/status-in%20progress-orange.svg)

🇧🇷 [Leia em português](README.pt-BR.md)

## 🎯 About

**argos-ndvi** is a microservice that monitors crop vigor on individual plots (*talhões*). It receives
the plot boundary as GeoJSON, searches a STAC catalog for Sentinel-2 L2A scenes, reads **only the pixels
inside the plot** from Cloud Optimized GeoTIFFs over HTTP, masks clouds with the Scene Classification
Layer (SCL) and returns:

- NDVI statistics (mean, median, min, max, standard deviation, p10, p90);
- **management zones** with area in hectares and percentage of the plot;
- an **alert** when a low-vigor patch is large enough to justify a field visit;
- the NDVI **time series** for a period.

It is part of the **Talos** farm management platform, but runs as an independent service with its own
REST contract. It was also the case study for an assignment in the *Fundamentals of Geoprocessing*
course at PUC Minas: the files exported by the CLI feed a thematic map built in QGIS.

Main use case: soybean plots in western Bahia, Brazil (UTM zone 23S).

## ✨ Highlights

- **Reads only what it needs:** windowed range requests on COGs, and the SCL band is read first, so
  scenes where the plot is too cloudy are discarded **before** downloading the red and NIR bands.
- **Correct reflectance:** scale and offset are read from each asset's `raster:bands` metadata (with a
  fallback on the processing baseline). Without the `-0.1` offset, an NDVI of 0.80 would come out as
  0.57.
- **Cloud cover measured inside the plot,** not for the whole Sentinel-2 tile.
- **Areas in hectares that match the official geometry:** the plot area is computed in SIRGAS 2000 /
  UTM, and zone areas are pixel counts times pixel area on the scene's native grid. The vector is
  reprojected, never the raster.
- **Agronomically aware alerts:** if most of the plot is below the low-vigor threshold, the service
  reports a probable early crop stage instead of a stress alert. This rule came from a real plot that
  showed a median NDVI of 0.25 right after emergence.
- **Tested without network access:** the test suite builds a synthetic Sentinel-2 scene on disk
  (64 ha plot, a 16 ha low-vigor strip and 1 ha of cloud) and checks the expected values.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    C["Client<br/>(Talos platform, curl, Swagger)"] -->|"POST GeoJSON"| API["FastAPI<br/>api.py · schemas.py"]
    U["Analyst"] -->|"argos exportar / argos serie"| CLI["CLI<br/>cli.py"]
    API --> A["Pipeline<br/>analise.py"]
    CLI --> A
    A --> G["geometria.py<br/>validation · SIRGAS 2000 / UTM area"]
    A --> CAT["catalogo.py<br/>STAC search · scene selection"]
    CAT -->|"STAC API"| ES[("Earth Search v1<br/>sentinel-2-c1-l2a")]
    A --> R["raster.py<br/>aligned window · plot mask"]
    R -->|"HTTP range requests"| COG[("Sentinel-2 COGs<br/>AWS Open Data")]
    A --> N["ndvi.py<br/>reflectance · NDVI · zones<br/>(numpy only, no I/O)"]
    CLI --> E["exportacao.py<br/>GeoTIFF + GeoJSON"]
    E --> Q["QGIS thematic map"]
```

### Per-scene pipeline

```mermaid
flowchart TD
    S["Plot polygon (WGS84)"] --> V["Validate GeoJSON<br/>compute area in SIRGAS 2000 / UTM"]
    V --> SR["STAC search<br/>keep scenes whose footprint contains the whole plot"]
    SR --> W["Reproject polygon to scene CRS<br/>window aligned to the 10 m and 20 m grids"]
    W --> SCL["Read SCL window"]
    SCL --> M{"Masked share of the plot<br/>≤ limit?"}
    M -- no --> PREV["Try the previous scene<br/>(red and NIR never downloaded)"]
    PREV --> W
    M -- yes --> B["Read B04 (red) and B08 (NIR)<br/>apply scale and offset"]
    B --> NDVI["NDVI on valid pixels only"]
    NDVI --> Z["Statistics · zoning · optional minimum-area filter"]
    Z --> OUT["Report: stats, zones in ha,<br/>alert, warnings, attribution"]
```

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| API | FastAPI, Pydantic v2, Uvicorn |
| Geospatial | rasterio (GDAL), pystac-client, Shapely 2, pyproj |
| Numerics | NumPy |
| Data | Sentinel-2 L2A Collection 1 via Earth Search (Element 84) on AWS Open Data |
| Quality | pytest (35 tests, no network), Ruff |

---

## 📦 Installation

Requires Python 3.11 or later.

```bash
git clone https://github.com/RafaelMouraG/argos-ndvi.git
cd argos-ndvi
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## 🚀 Usage

### REST API

```bash
uvicorn argos.api:app --reload
```

Interactive documentation at `http://localhost:8000/docs`.

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/health` | Service check |
| `POST` | `/api/v1/ndvi/analise` | Diagnosis from the most recent scene where the plot is clear |
| `POST` | `/api/v1/ndvi/serie-temporal` | Mean and median NDVI per date over a period |

Example request:

```json
{
  "talhao_id": "talhao-norte-01",
  "geometria": { "type": "Polygon", "coordinates": [[[-45.7995, -12.1024], "..."]] },
  "data_inicio": "2026-10-20",
  "data_fim": "2026-11-20",
  "max_mascarado_talhao": 10,
  "zoneamento": "absoluto",
  "limiares": [0.10, 0.30, 0.60]
}
```

Zoning can be **absolute** (configurable NDVI thresholds, default 0.10 / 0.30 / 0.60) or **relative**
to the plot median (default tolerance of 15%), because fixed thresholds depend on the crop and its stage.

Main response fields:

| Field | Meaning |
| --- | --- |
| `area_total_ha` | Vector area of the plot in SIRGAS 2000 / UTM (`src_area`) |
| `pct_mascarado_talhao` | Share of the plot discarded by the SCL (cloud, shadow, cirrus, defect) |
| `area_valida_ha`, `area_mascarada_ha` | Area of the pixels used and discarded |
| `correcao_radiometrica` | Scale and offset applied to convert digital numbers into reflectance |
| `estatisticas_ndvi` | Mean, median, min, max, standard deviation, p10 and p90 |
| `zoneamento.zonas` | Area and percentage of each vigor class |
| `alerta` | Set when the low-vigor class exceeds `limiar_alerta_pct`. In absolute mode, if the plot median is already low, it becomes an early-stage warning instead |
| `avisos` | NDVI saturation, edge effect, masked area |

### Command line

Export the files for a thematic map in QGIS:

```bash
argos exportar exemplos/talhao_exemplo.geojson --inicio 2026-10-20 --fim 2026-11-20 \
  --saida saida/ --zoneamento relativo --area-minima 0.5
```

`--area-minima` merges zone patches smaller than the given area (in hectares) into the dominant
neighboring class, which removes the "salt and pepper" effect of pixel-by-pixel classification. On a
real plot, 0.5 ha reduced about 100 polygons per zone to 2 to 4. Output: `ndvi_<date>.tif` (float32 in
the scene CRS), `zonas_<date>.geojson` (WGS84) and `relatorio_<date>.json`.

```bash
argos serie exemplos/talhao_exemplo.geojson --inicio 2026-10-01 --saida serie.csv
```

`exemplos/talhao_exemplo.geojson` is a fictitious polygon of about 47 ha near Luís Eduardo Magalhães
(Bahia), for testing only. Keep real plot polygons in `talhoes/`: the folder is ignored by git, so
property coordinates never reach this public repository.

### Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `ARGOS_PROVEDOR` | `earth-search` | STAC provider |
| `ARGOS_MAX_AREA_HA` | `5000` | Largest plot accepted |
| `ARGOS_MAX_WORKERS` | `4` | Threads used by the time series |
| `ARGOS_MAX_CENAS_SERIE` | `150` | Largest number of scenes in one time series |

---

## 📁 Project structure

```
argos-ndvi/
├── src/argos/
│   ├── config.py        # STAC providers, masked SCL classes, GDAL options, limits
│   ├── geometria.py     # GeoJSON validation, vector reprojection, SIRGAS 2000 / UTM area
│   ├── catalogo.py      # STAC search, scene selection, radiometric scale and offset
│   ├── raster.py        # Grid-aligned window, partial COG reads, plot mask, minimum-area filter
│   ├── ndvi.py          # Reflectance, NDVI, statistics and zoning (numpy only)
│   ├── analise.py       # Pipeline orchestration and report
│   ├── exportacao.py    # NDVI GeoTIFF and zones GeoJSON for QGIS
│   ├── api.py           # FastAPI app and error handlers
│   ├── schemas.py       # Pydantic request and response contracts
│   └── cli.py           # argos exportar / argos serie
├── tests/               # Synthetic scene fixtures, no network
└── exemplos/            # Fictitious example plot
```

## 🧭 Design decisions

1. **Default provider: Earth Search v1, collection `sentinel-2-c1-l2a`**, assets `red` (B04), `nir`
   (B08) and `scl`.
2. **Mandatory radiometric correction:** `reflectance = DN × scale + offset`, read from `raster:bands`.
   Negative reflectance is clipped to 0.
3. **Reproject the vector, never the raster.**
4. **SCL aligned without interpolation:** the window is aligned to the 20 m grid and each SCL pixel is
   replicated 2 × 2. Masked classes: 0, 1, 3, 8, 9, 10.
5. **Whole plot inside one scene:** no mosaicking between tiles yet.
6. **Synchronous endpoints (`def`, not `async def`)**, because rasterio I/O is blocking; the time series
   uses a thread pool with one dataset handle per thread.
7. **Copernicus attribution in every output** (JSON, GeoTIFF and GeoJSON).

## 🗺️ Roadmap

- [x] REST API and CLI for single-scene analysis and time series
- [x] Absolute and relative zoning, minimum-area filter, stage-aware alerts
- [ ] **NDRE** with the `rededge1` asset (B05, 20 m) to reduce NDVI saturation on closed canopy
- [ ] Scene mosaicking for plots on the border between tiles
- [ ] Other providers (Brazil Data Cube, Microsoft Planetary Computer)
- [ ] Colorized PNG in the response
- [ ] Result cache per plot and scene; authentication

## 🌍 Data

Contains modified Copernicus Sentinel data, processed by Argos. Sentinel-2 imagery is distributed free
of charge by the Copernicus programme; the STAC catalog and the COGs come from Earth Search
(Element 84) on AWS Open Data.

## 👨‍💻 Author

**Rafael Moura**, [@RafaelMouraG](https://github.com/RafaelMouraG)
