# ShoreMonitor — Geospatial Coastal Monitoring Pipeline

## Overview

Detect and measure shoreline change along the Kenyan coast using Sentinel-2 imagery, Python, and QGIS. Current scope: Mombasa–Nyali–Bamburi–Shanzu test area, 2021–2024.

## Features

- STAC-based Sentinel-2 acquisition from Microsoft Planetary Computer.
- Cloud masking, MNDWI water classification, shoreline candidate extraction.
- Transect generation and shoreline-position measurement.
- Multi-year change-rate calculation.
- QGIS-based visual QA and cartography.

## Repository structure

```
config/       Study area geometry and related configuration.
data/         Raw, interim, and processed raster/vector data (not committed).
notebooks/    Ordered Jupyter notebooks implementing the pipeline.
src/          Python package `shoremonitor`.
qgis/         QGIS project files for visual QA and cartography.
outputs/      Generated figures, maps, tables, and QA logs.
docs/         (not present in current repository).
tests/        (not present in current repository).
```

## Requirements and setup

- Python 3.13 (see `.python-version`).
- Dependencies are managed with uv; install via `uv sync`.
- Register the JupyterLab kernel: `uv run python -m ipykernel install --user --name shoremonitor`.
- QGIS 3.x for QA and maps (project: `qgis/shoremonitor_qa.qgz`).

## Workflow

1. `01_getting_data.ipynb` — STAC search and Sentinel-2 scene catalog.
2. `02_imagery_preprocessing.ipynb` — Cloud masking and preprocessing QC.
3. `03_shoreline_extraction.ipynb` — MNDWI water classification and shoreline candidates.
4. `04_shoreline_qa.ipynb` — Shoreline QA and visual checks.
5. `05_transects.ipynb` — Transect generation.
6. `06_shoreline_positions.ipynb` — Shoreline-position measurement along transects.
7. `07_multiyear_extraction.ipynb` — Multi-year extraction and summary.
8. `08_shoreline_change.ipynb` — Change-rate calculation and map.
9. `09_change_qa.ipynb` — Change-rate QA.

## Data

- Source: Sentinel-2 L2A via Microsoft Planetary Computer STAC.
- Collection: `sentinel-2-l2a`.
- Assets: B03, B04, B08, B11, SCL.
- Study area bounds from `config/study_area.geojson`.
- Raw and intermediate data are not committed to Git.

## Outputs

- Scene catalog CSV: `data/raw/sentinel-2/sentinel2_scene_catalog_2024.csv`.
- Shoreline candidate GeoPackages: `data/processed/mombasa_test/2024/shoreline_2024*.gpkg`.
- Transect files: `outputs/transects/2024/shoreline_transects_2024.gpkg`, `.csv`.
- Position tables: `outputs/positions/2024/shoreline_positions_2024.gpkg`, `.csv`.
- Change-rate CSV: `outputs/change/shoreline_change_rates.csv`.
- Maps: `outputs/change/shoreline_change_map.html`, `outputs/transects/2024/shoreline_transects_map.html`, `outputs/positions/2024/shoreline_positions_map.html`.

## Known limitations

- Coastal NoData-edge artifact still under investigation.
- Change rates are preliminary until QA is complete.
- Single test area only; not yet scaled to the full coast.

## QA and validation

- Review CSV log: `outputs/qa/mombasa_test/2024/manual_shoreline_review_2024.csv` tracks issues with `review_id`, `issue_type`, `severity`, `observation`, `recommended_action`, `review_status`.
- Completed: shoreline QA overview and QC figures generated.
- Pending: coastal NoData-edge artifact investigation; final QA of change rates.

## License and acknowledgements

- License: TBD.
- Data: Microsoft Planetary Computer and ESA Sentinel-2.
