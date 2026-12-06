<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.svg">
    <img src="assets/brand/logo.svg" alt="ovc logo" width="200">
  </picture>
</p>

<h1 align="center">OVC — Overlap Violation Checker</h1>

<p align="center">
  <strong>Find overlaps and gaps in polygon layers, on a map</strong><br>
  <em>Runs on your computer, offline. Also a building and road QC pipeline for the command line and Python.</em>
</p>

<p align="center">
  <a href="https://github.com/AmmarYasser455/ovc/releases"><img src="https://img.shields.io/github/v/tag/AmmarYasser455/ovc?sort=semver&label=version&style=flat-square" alt="Latest version"></a>
  <a href="https://github.com/AmmarYasser455/ovc"><img src="https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square" alt="Python"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License"></a>
  <a href="https://github.com/AmmarYasser455/ovc/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/AmmarYasser455/ovc/ci.yml?style=flat-square&label=CI" alt="CI"></a>
</p>

---

## Check a layer from a map

Open OVC, choose a polygon layer, run the checks, click a finding to zoom to it, and save the findings as a GIS layer. No commands are needed.

<p align="center">
  <img src="docs/assets/ovc-map-app.png" alt="OVC: ribbon, Contents pane, and a 10 m² gap and 30 m² overlap found in the example parcels" width="900">
</p>

### Install OVC on Windows

1. Download **[OVC-Setup.exe](https://github.com/AmmarYasser455/ovc/releases/latest/download/OVC-Setup.exe)**. This link always gives the newest version.
2. Run it and follow the steps (Next, Install). No administrator rights are needed; to install for every user of the PC, choose that on the first page.
3. Open **OVC** from the Start menu or the desktop icon. A splash window appears, then OVC opens in its own window.

OVC runs on your computer only and works offline. Windows may show a SmartScreen notice the first time because the installer is not code-signed; choose **More info**, then **Run anyway**. Uninstall it from Windows Settings > Apps like any other program.

**Updates.** When a new version is released, OVC shows a bar at the top with **Install update**. One click downloads the new installer, checks it against its published SHA-256, closes OVC, upgrades it and opens it again. The check sends one request to GitHub when OVC starts; nothing about you or your data is sent, and it can be turned off in **Project > Settings**.

No installer wanted? The [portable zip](https://github.com/AmmarYasser455/ovc/releases/latest/download/OVC-windows.zip) runs without installing: extract it and double-click `OVC.exe`. It shows new versions too, but updating it means downloading again.

### Projects, data and settings

- **Project tab.** **New**, **Open**, **Save** and **Save As** work with OVC projects (`.ovcproj`). A project keeps the layers, their order, symbology and visibility, the map view and the basemap; the data stays in its own files. Paths are also stored relative to the project, so a project folder can be moved or shared. Recent projects are listed on the Project tab; OVC offers to save before it closes a changed project.
- **Catalog.** Next to **Contents**, the **Catalog** pane browses folders: double-click a data file, or drag it onto the map, to add it.
- **Settings** (Project > Settings): theme, update checks, the **default basemap** for new projects (OpenStreetMap, CARTO light or dark, OpenTopoMap, or your own XYZ tile address) and **keyboard shortcuts**, each of which can be changed. Settings are kept in `%USERPROFILE%\.ovc\settings.json`.

### Review workflow

1. **Add Data.** The Windows file dialog opens; pick a GeoPackage, Shapefile, GeoJSON, FlatGeobuf, GML or KML. Or drag files from Explorer onto OVC (for a shapefile, all its files or its folder). If a file has several layers, tick the ones to add.
2. **Contents.** Layers are listed in drawing order with a visibility box and their symbol. Drag to reorder; right-click for Zoom To Layer, Symbology, Properties, Move Up/Down and Remove. Drag a pane's edge to resize it; drag it narrow (or use its header button) to tuck it into a rail at the window edge, and click the rail to bring it back. Removing a layer only takes it off the map.
3. **OVC Toolbox.** Click **OVC Toolbox** on the ribbon. The Geoprocessing pane lists the tools: **Topology > Find Overlaps** needs only the input layer; **Find Gaps** also needs a coverage layer, the area that should be fully covered, such as a parcel block. Each parameter explains what it needs. Press **Run**.
4. **Results.** The banner says whether the run is clean, found issues, is partial (features were skipped) or failed. A file that cannot be read is a failed run, never "0 issues".
5. **Review.** Click a finding in the list or on the map. OVC zooms to its geometry, outlines the source features and shows the check, the feature IDs, the area in m² and the reason. Filter by issue type, add a review note, or press **Delete** to dismiss a finding (**Restore** brings it back). **Select** (S) picks features: click one, or drag a rectangle for many; Shift adds to the selection and Ctrl removes. Selected features are outlined in cyan and their attributes are listed.
6. **Export Findings** (Ctrl+E). Save them as a GeoPackage in the layer's CRS, or as GeoJSON in WGS 84. Dismissed findings are left out; notes are saved. Your input files are opened read-only and never changed.

Something wrong? **Help > Report a Bug** opens a pre-filled GitHub issue.

### Measure

**Map > Distance** (M) and **Area** (Shift+M): click points on the map, then double-click or press Enter. Lengths and areas are geodesic, on the WGS 84 ellipsoid, so they do not depend on the map's Web Mercator display.

### Edit a layer

1. Choose the layer in Contents, then **Edit > Start Editing** (E), or right-click the layer > **Edit Features**.
2. **Create**: draw a polygon, rectangle, circle, line or point into the same layer. Drawing snaps to the layer's features.
3. **Modify** the selected features: **Move** (G) and **Rotate** (R) by dragging on the map, **Vertices** (V) to drag, add (drag a midpoint) or remove (right-click) vertices; press **Finish** or Enter. **Merge** joins the selected features (the first one keeps its attributes), **Split** cuts one feature along a line you draw, **Delete** removes them.
4. **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) as often as needed. While you edit, the map and the OVC tools use the edited shapes, so you can re-run a check before saving.
5. **Save Edits** writes the layer back to its file. A copy of the original file is kept first in `%USERPROFILE%\.ovc\backups`. In a GeoPackage, the other layers are left as they are. **Discard** throws the unsaved edits away.
6. **Export Layer** saves the layer, with its edits, as a new GeoPackage, shapefile, GeoJSON, FlatGeobuf, GML or KML file.

### Example data

The repository includes [`examples/sample/ovc_sample.gpkg`](examples/sample/ovc_sample.gpkg), a synthetic block in EPSG:32636 (metres), used by the tests. Add it with **Add Data** to try the checks. Expected results:

| Layer | Checks | Findings |
|---|---|---|
| `parcels`, coverage layer `block` | Overlaps + Gaps | Overlap P2/P3, **30 m²**. Gap beside P8, **10 m²**, touching the block edge. The pond (a hole in `block`) is not a gap. |
| `buildings` | Overlaps | Overlap B1/B2, **16 m²**. Duplicate B3/B4, **100 m²**. B6 inside B5, **9 m²**. The courtyard in B7 and the wall shared by B7 and B8 are not findings. |

[`examples/sample/make_sample.py`](examples/sample/make_sample.py) rebuilds the file.

## What the checks report

**Overlaps.** Every pair of distinct features whose intersection has area, reported once per pair with the full intersection (all parts). Features that only share an edge or a vertex do not overlap. Each finding has one of three issue types, and all three count as overlap findings:

| Issue type | Meaning |
|---|---|
| `overlap` | The features share part of their area. |
| `containment` | At least 98% of the smaller feature lies inside the other. |
| `duplicate` | The shared area is at least 98% of both features: identical or near-identical polygons. Three identical features give three duplicate pairs. |

**Gaps.** Each connected part of the coverage area that no feature covers, with its area and whether it touches the edge of the coverage area. Holes in the coverage polygons are not expected to be covered. OVC never derives the coverage area from a bounding box or hull; without a coverage layer the gap check does not run and the overlap check still does.

**Input quality.** Features that cannot be checked are listed, never dropped silently.

| Input | What OVC does |
|---|---|
| Layer has no CRS | The run fails with an explanation. In the app you can declare the EPSG code for that run; the file is not changed. |
| Invalid polygon (for example self-intersecting) | Reported with the reason and skipped. The run is partial and the gap check is marked incomplete, because the area that feature covers is unknown. With **Repair invalid geometries in memory** on, it is repaired for the run and checked. |
| Empty geometry, point or line | Reported and skipped; it covers no area. The run is partial. |
| Repeated or missing values in your ID field | Reported as a warning. Every finding also carries the FID stored in the file (QGIS `$id`). |
| A geometry operation fails | The affected pair is listed and the check is marked incomplete. |

**Areas and thresholds.** Areas are in square metres. If the layer's CRS is projected and distorts area by at most 1% over the layer (a UTM zone or national grid used where it is meant to be used), OVC measures planar area in that CRS and converts feet to metres, so the numbers match your GIS. If the layer is in degrees, or in a projection such as Web Mercator that distorts area more than that, OVC reprojects in memory to the WGS 84 / UTM zone at the layer's centre. The method used is shown with the results and stored in the export. Findings smaller than the limit (default 0.01 m² for overlaps and for gaps) are not reported; a finding whose area equals the limit is reported, and a limit of 0 reports everything with any area.

**Export.** The GeoPackage has an `ovc_findings` layer (MultiPolygon, in the source layer's CRS) with `issue_type`, `fid_a`, `fid_b`, `id_a`, `id_b`, `area_m2`, `overlap_ratio`, `related_fids`, `reason` and `review_note`, plus an `ovc_run_summary` table with the status, options, area method and skipped features.

## Building and road QC pipeline

OVC also runs a batch QC pipeline for building and road datasets from the command line:

- Building overlaps, classified as duplicate, contained, partial or sliver
- Boundary compliance and building-on-road conflicts
- Road network checks: disconnected segments, self-intersections, dangles
- Geometry quality: invalid geometry, area reasonableness, compactness, road setback
- GeoPackage, CSV and HTML web map outputs, with an optional [GeoQA](https://github.com/AmmarYasser455/geoqa) pre-check

<div align="center">
<img src="docs/assets/buildings_wm.jpg" alt="OVC building QC web map" width="800"/>
</div>

## Showcase

OVC run on real OpenStreetMap data for downtown Cairo: 262 building footprints
and 163 roads, checked for building overlaps and for buildings that reach onto a
road centre-line (1 m buffer, UTM zone 36N). Report, data source and license:
[showcase/README.md](showcase/README.md).

![Downtown Cairo showcase map](showcase/map.png)

- [Web map](showcase/index.html) · [Notebook](showcase/showcase.ipynb) ·
  [Result GeoJSON](showcase/map.geojson) · [Script](showcase/make_showcase.py)
- Rebuild offline with `python showcase/make_showcase.py`.

## Install with Python

```bash
pip install "git+https://github.com/AmmarYasser455/ovc.git"
```

Python 3.10 or newer on Windows, Linux or macOS. Add `@v3.3.0` (or another [tag](https://github.com/AmmarYasser455/ovc/tags)) to the URL for a fixed version. Install from the repository; the name `ovc` on PyPI belongs to another project. This installs three ways in:

| Command | What it does |
|---|---|
| `ovc-gui` | Opens the map app (same as `OVC.exe`): in its own window on Windows, in your browser elsewhere |
| `ovc check FILE` | Overlap and gap check of one polygon layer |
| `ovc --buildings FILE ...` | Building and road QC pipeline |

All of them, and the Python API, use the same engine in [`ovc/engine`](ovc/engine).

## Command line

```bash
# Overlaps in one layer; exit code 0 clean, 1 issues, 2 partial, 3 failed
ovc check parcels.gpkg --layer parcels --id-field parcel_ref --out findings.gpkg

# Overlaps and gaps against a coverage layer
ovc check parcels.gpkg --layer parcels --gaps --coverage parcels.gpkg --coverage-layer block

# Building QC pipeline (also: python scripts/run_qc.py ...)
ovc --buildings buildings.shp --out outputs
ovc --buildings buildings.shp --roads roads.shp --boundary boundary.shp --out outputs
ovc --buildings buildings.shp --roads roads.shp --road-qc --precheck --out outputs
```

`ovc check --help` and `ovc --help` list every option.

## Python API

```python
import ovc

result = ovc.check_file(
    "parcels.gpkg", "parcels",
    check_gaps=True, coverage_path="parcels.gpkg", coverage_layer="block",
)
print(result.status, result.counts_by_type())   # issues {'overlap': 1, 'gap': 1}
ovc.export_findings(result, "findings.gpkg")

# On a GeoDataFrame you already have
result = ovc.check_polygons(gdf, min_overlap_area_m2=0.5)

# Building QC pipeline
from pathlib import Path
outputs = ovc.run_pipeline(buildings_path=Path("buildings.shp"), out_dir=Path("outputs"))
```

The geometry quality functions (`find_duplicate_geometries`, `find_invalid_geometries`, `find_unreasonable_areas`, `compute_compactness`, `find_min_road_distance_violations`) are documented in the [API reference](docs/api-reference.md).

## GeoQA Integration

OVC integrates with [**GeoQA**](https://github.com/AmmarYasser455/geoqa) — a Python package for geospatial data quality assessment — as a **data-readiness gate** before running the QC pipeline.

When you pass `--precheck`, OVC uses GeoQA to:

1. **Profile** each input dataset (buildings, roads, boundary)
2. **Compute** a quality score (0–100) based on geometry validity, attribute completeness, and CRS
3. **Detect** invalid, empty, duplicate, and null geometries
4. **Run** topology checks (slivers, bad rings, overlaps)
5. **Classify** issues as **warnings** (proceed with caution) or **blockers** (stop — fix data first)
6. **Generate** HTML quality reports for each dataset

If a dataset has blockers, OVC logs a warning and continues, so check the pre-check summary and reports before trusting the results. GeoQA is installed with OVC; there's no separate install step.

**Try it in 5 minutes:** the [GeoQA → OVC walkthrough](examples/geoqa-to-ovc/README.md) runs both tools on a tiny dataset with a planted overlap and a building on a road. It shows what GeoQA reports, what OVC adds, and where each result lands.

| Workflow Step | Tool | What It Does |
|---|---|---|
| **Data Readiness** | GeoQA | Profile, validate, and score input datasets |
| **Building QC** | OVC | Overlap, boundary, and road conflict detection |
| **Road QC** | OVC | Disconnected segments, self-intersections, dangles |

## Quality Checks

### Building QC

| Check | Description |
|---|---|
| Overlap Detection | Duplicate, contained, partial and sliver overlaps (shared engine) |
| Boundary Compliance | Buildings touching or outside administrative boundary |
| Road Conflict | Buildings conflicting with road geometries |
| Duplicate Geometry | Identical building footprints (WKB comparison) |
| Invalid Geometry | Self-intersections, topology errors |
| Area Reasonableness | Unreasonably small or large buildings |
| Compactness Score | Polsby-Popper shape regularity check |
| Road Setback | Buildings too close to roads |

### Road QC

| Check | Description |
|---|---|
| Disconnected Segments | Roads not connected to the network |
| Self-Intersections | Roads that cross themselves |
| Dangles | Dead-end endpoints (incomplete digitization) |

## Pipeline outputs

```
outputs/
├── precheck/                      # GeoQA quality reports (when --precheck)
│   ├── buildings_quality_report.html
│   ├── roads_quality_report.html
│   └── boundary_quality_report.html
├── building_qc/
│   ├── building_qc.gpkg          # GeoPackage with issue layers
│   ├── building_qc_map.html      # Interactive web map
│   └── building_qc_metrics.csv   # Summary metrics
└── road_qc/                      # When --road-qc is enabled
    ├── road_qc.gpkg
    ├── road_qc_map.html
    └── road_qc_metrics.csv
```

| Output Type | Description |
|---|---|
| **GeoPackage** | Spatial layers containing detected issues |
| **CSV reports** | Summary statistics and metrics |
| **HTML web map** | Interactive map for visual inspection |
| **HTML quality report** | GeoQA pre-check assessment (when enabled) |

## Pipeline configuration

Pipeline thresholds are set in `ovc/core/config.py`:

| Parameter | Default | Description |
|---|---|---|
| `duplicate_ratio_min` | 0.98 | Covered share of both buildings for `duplicate`, of the smaller one for `contained` |
| `partial_ratio_min` | 0.30 | Covered share of the smaller building for `partial`; below it the overlap is a `sliver` |
| `min_intersection_area_m2` | 0.5 | Smallest overlap reported (an equal area is reported) |
| `road_buffer_m` | 1.0 | Buffer distance around roads |

## Repository layout

```
ovc/
├── engine/       # Topology engine: overlaps, gaps, input quality, area measurement (no I/O)
├── io/           # Read layers with their FIDs; export findings
├── api.py        # check_file(): read a layer and run the engine
├── app/          # Map app: local server, launcher, browser UI (static/)
├── cli.py        # ovc command
├── checks/ loaders/ export/ metrics/ core/   # Building QC pipeline
├── precheck/     # GeoQA pre-check
└── road_qc/      # Road network QC
packaging/windows/  # OVC.exe build
examples/           # Sample generator, GeoQA -> OVC walkthrough
tests/              # Engine fixtures, I/O, server, CLI and browser workflow tests
```

Design notes are in [ARCHITECTURE.md](ARCHITECTURE.md). To add a check or an issue type, follow [Adding a check](CONTRIBUTING.md#adding-a-check).

## Supported Formats

All vector formats readable by GeoPandas/Fiona: Shapefile, GeoJSON, GeoPackage, KML, GML, File Geodatabase, and more via GDAL/OGR drivers.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| "The layer has no CRS" | Shapefile without a `.prj`, or a file exported without CRS | Define the CRS in your GIS, or declare the EPSG code in the app for that run |
| Partial run | Invalid, empty or non-polygon features were skipped | Open **skipped features** in the results; fix them or turn on in-memory repair |
| The map draws no features | The layer has more than 20,000 features | All features are still checked; the features behind a finding are drawn when you select it |
| OVC did not open | Start-up error | See `.ovc\ovc-app.log` in your user folder |

## Development

```bash
pip install -e ".[dev]"
pytest                                   # engine, I/O, server, CLI
pip install playwright && python -m playwright install chromium
pytest tests/test_gui_workflow.py        # the click-through workflow in a browser
pre-commit run --all-files
```

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Author

**Ammar Yasser**

- GitHub: [@AmmarYasser455](https://github.com/AmmarYasser455)
- LinkedIn: [Ammar Yasser](https://www.linkedin.com/in/ammar-yasser522)

## License

[MIT License](LICENSE)

## Acknowledgments

OVC works alongside [GeoQA](https://github.com/AmmarYasser455/geoqa). It is built on [GeoPandas](https://geopandas.org/), [Shapely](https://shapely.readthedocs.io/), [pyogrio](https://pyogrio.readthedocs.io/) and [Folium](https://python-visualization.github.io/folium/). The map app bundles [Leaflet](https://leafletjs.com/) (BSD 2-Clause, [license](ovc/app/static/vendor/leaflet/LICENSE)) and [Lucide](https://lucide.dev) icons (ISC, [license](ovc/app/static/vendor/lucide/LICENSE)).

## Citation

```bibtex
@software{ovc2026,
  title   = {OVC: Overlap Violation Checker for Geospatial Data},
  author  = {Ammar Yasser Abdalazim},
  year    = {2026},
  url     = {https://github.com/AmmarYasser455/ovc},
  license = {MIT}
}
```
