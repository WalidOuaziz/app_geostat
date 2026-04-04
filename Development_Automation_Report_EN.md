# Development & Automation Report

## Wildfire Analysis Platform (PACA) — Technical and Reproducibility Report

**Project context.** This report documents the development and automation approach used in the Streamlit-based wildfire analysis application located in `app_web`. The application ingests wildfire records (2015–2022), classifies events by size, performs spatio-temporal analysis around large fires, and exports analytical results for operational and scientific use.

**Scope requested.** The report focuses on four dimensions:
1. Development and automation workflow;
2. Scripts and tools used (Python and GIS stack);
3. Reproducibility and operational repeatability;
4. Deliverables and outputs, including tables, GeoPackage-ready structures, and raster-ready products.

---

## 1) Development & Automation

### 1.1 Application architecture

The solution follows a modular architecture with a lightweight web front-end and dedicated analytical modules:

- **`app.py`**: orchestrates user interaction, parameterization, filtering, statistics, visual rendering, and export triggers;
- **`modules/data_processing.py`**: data loading, cleaning, classification, distance/buffer logic, trend and parameter analysis;
- **`modules/visualizations.py`**: interactive charts and map layers (Plotly, optional GeoPandas geometry loading);
- **`modules/export.py`**: multi-sheet Excel and CSV exports.

This separation of concerns supports maintainability and allows independent evolution of data science logic, user interface, and deliverable generation.

### 1.2 Automation strategy

Automation is implemented at two levels:

1. **Intra-run automation (inside one execution)**
   - Cached data loading and classification (`@st.cache_data`) reduce re-computation;
   - Vectorized calculations (NumPy/Pandas) optimize spatial filtering and statistical computation;
   - Automated iteration over all candidate large fires to generate uniform, repeatable indicators.

2. **User-driven workflow automation (parameterized pipeline)**
   - Users define time window, buffer radius, and fire-size thresholds in the interface;
   - The same deterministic analytical sequence is applied to all records;
   - Output files are generated automatically with consistent naming conventions by year range.

This hybrid automation model balances scientific control (explicit parameters) and operational speed (one-click export).

### 1.3 Data logic enforced by design

The analytical engine encodes strict selection criteria for precursor events around each large fire:

- **Temporal criterion**: events must occur in a configurable number of days *before* the target large fire;
- **Spatial criterion**: events must fall within a configurable circular buffer around the target location;
- **Minimum-count criterion**: a minimum number of small precursor fires can be required to validate a large-fire case.

These rules are consistently applied and prevent ambiguity in case selection. Because these constraints are embedded in code—not manual spreadsheet operations—the workflow remains auditable and reproducible.

### 1.4 Operational automation quality

From a delivery perspective, the current codebase already includes key automation quality practices:

- deterministic filters and transformations;
- explicit parsing and schema harmonization for alternate source columns;
- robust handling of missing values in critical fields;
- direct export from validated in-memory analytical tables;
- integrated visualization and export in one runtime context.

For production hardening, the next automation step would be adding batch execution (e.g., CLI mode for scheduled daily/weekly runs) and artifact versioning (timestamped folders with hash-based metadata files).

---

## 2) Scripts Used (Python and GIS Tools)

### 2.1 Core Python stack

The environment declared in `requirements.txt` uses:

- **Streamlit** for interactive execution and UI orchestration;
- **Pandas / NumPy** for ETL-like tabular transformations and vectorized numerical operations;
- **Plotly** for map and chart rendering;
- **SciPy / scikit-learn / statsmodels** for statistical and dependency analyses (correlation, causality-related diagnostics);
- **OpenPyXL / XlsxWriter** for structured Excel output;
- **GeoPandas** as optional GIS bridge for reading spatial boundaries and CRS-aware operations.

This selection is coherent for mixed data-science + GIS analytics and supports progression toward full geospatial export pipelines.

### 2.2 Primary analytical scripts

#### `modules/data_processing.py`

This module is the computational core. It implements:

- CSV ingestion with tolerant parsing and decimal normalization;
- schema harmonization (`join_*` and non-`join_*` variants);
- coordinate conversion and numeric coercion;
- fire-size categorization (small / medium / large);
- spatial filtering through distance-to-point buffer logic;
- temporal trend estimation and precursor analytics;
- environmental parameter trend/correlation pre-processing.

The module is deterministic under fixed parameters and fixed input data, which is critical for reproducibility.

#### `modules/visualizations.py`

This module builds interpretation layers:

- category distributions and annual trend charts;
- interactive map with large-fire markers and dynamic buffers;
- optional boundary overlay from GIS files (GeoPandas-backed parquet geometry read);
- comparative and correlation-oriented plots for exploratory and reporting use.

Although this is primarily a visualization module, it plays a workflow role by exposing QA checks (e.g., visual sanity checks of geospatial logic).

#### `modules/export.py`

This module controls analytical artifact generation:

- multi-sheet Excel report with large-fire summary, analysis details, and buffered-event details;
- optional correlation summary sheet and explanatory sheet;
- semicolon-separated CSV exports for broad compatibility.

It acts as the formal bridge between interactive analysis and external deliverables.

### 2.3 GIS tools and geospatial methods

The project currently applies GIS concepts via Python libraries rather than desktop GIS scripting:

- **Coordinate space**: Lambert-93 source coordinates are used for distance calculations;
- **Buffer logic**: radial proximity filtering around large-fire points;
- **CRS-aware overlay (optional)**: boundary loading/conversion via GeoPandas when the boundary dataset is available.

This approach is suitable for transparent, scriptable geospatial workflows and can be integrated with QGIS/ArcGIS post-processing if required by downstream teams.

---

## 3) Reproducibility of the Workflow

### 3.1 Reproducibility baseline already present

The workflow is reproducible at a technical level because:

- dependencies are declared in `requirements.txt`;
- pipeline behavior is parameter-driven and explicit;
- transformations are code-defined and not manual;
- exports are generated from deterministic in-memory structures;
- source data path is fixed relative to the project root.

Given a fixed code revision, fixed dependencies, and unchanged source CSV, repeated execution yields consistent outputs for the same parameters.

### 3.2 Reproducible run protocol

A robust protocol for reproducing results is:

1. Clone/open the repository at a known revision;
2. Create and activate an isolated Python environment;
3. Install dependencies from `requirements.txt`;
4. Launch with `streamlit run app.py`;
5. Apply analysis parameters (years, thresholds, buffer, temporal window);
6. Export artifacts and archive them with metadata.

For team reproducibility, the analysis parameter set should be saved with each output package (e.g., JSON sidecar file).

### 3.3 Recommended reproducibility controls

To elevate reproducibility from “good practice” to “audit-ready,” implement:

- **Version locking**: pin all package versions (or maintain a frozen lock file);
- **Input fingerprinting**: generate checksum (SHA256) of source datasets;
- **Run manifest**: write `run_metadata.json` containing timestamp, Git commit hash, parameters, environment, and file checksums;
- **Deterministic output folders**: e.g., `outputs/YYYYMMDD_HHMMSS/`;
- **Automated validation**: pre-run checks on required columns, date parsing rates, and coordinate validity.

These controls are straightforward to automate in Python and significantly improve scientific traceability.

### 3.4 Reproducibility risk notes

Current implementation is operationally strong, but two points should be managed:

- documentation and code references to source file names should remain synchronized to avoid path confusion;
- optional GIS overlays depend on available local files, so packaging of spatial boundary assets should be standardized.

Neither point is a blocker, but formalizing them improves consistency across contributors and machines.

---

## 4) Outputs (GeoPackage, Rasters, Tables)

### 4.1 Current outputs produced by the application

The deployed workflow currently produces **tabular deliverables** directly:

1. **Excel workbook (`.xlsx`)**
   - multi-sheet reporting (large fires, analysis summaries, buffered events, correlation summary/explanations);
2. **Filtered CSV (`.csv`)**
   - period-filtered full dataset for re-use in external tools;
3. **Analysis CSV (`.csv`)**
   - compact summary table for reporting and statistical post-processing.

These exports are immediately usable in spreadsheet tools, Python notebooks, BI tools, and GIS platforms that ingest tabular data.

### 4.2 GeoPackage deliverables (implementation-ready extension)

The current codebase does not yet export GeoPackage directly, but it already contains all required ingredients (coordinates, categories, buffer logic, optional GeoPandas dependency). A standardized GeoPackage export can be added with three layers:

- **`large_fires_points`**: point layer of validated large fires;
- **`buffer_zones`**: polygon layer of generated circular buffers;
- **`fires_in_buffers`**: point layer of small/medium fires linked to each large fire.

Suggested attribute fields include fire ID, event date, category, area in hectares, buffer radius, temporal window, and distance-to-target. This design supports immediate use in QGIS/ArcGIS and enables cartographic QA and spatial joins.

### 4.3 Raster deliverables (implementation-ready extension)

Rasters are not currently generated by the Streamlit app, but the analytical outputs can feed raster production workflows such as:

- **event density raster** (kernel or cell-count density);
- **distance-to-large-fire raster**;
- **risk proxy raster** combining frequency, trend slope, and environmental indicators.

These rasters can be produced with GDAL/rasterio pipelines and exported as GeoTIFF for interoperability. Metadata should include CRS, pixel size, extent, nodata value, and generation parameters.

### 4.4 Output governance and naming conventions

For reproducible operations across teams, recommended naming templates are:

- `analysis_incendies_<year_start>_<year_end>.xlsx`
- `incendies_filtres_<year_start>_<year_end>.csv`
- `resultats_analyse_<year_start>_<year_end>.csv`
- `fires_package_<year_start>_<year_end>.gpkg` (extension)
- `fire_density_<year_start>_<year_end>.tif` (extension)

A companion metadata file should be generated with each run to document source, parameters, and software versions.

---

## Conclusion

The project already implements a strong automation foundation for wildfire spatio-temporal analysis with deterministic, modular Python code and operational exports. The current production outputs are robust tabular artifacts (Excel and CSV), while the technical stack is fully prepared for geospatial deliverables such as GeoPackage layers and raster products.

From a development and automation perspective, the main maturity gains now come from explicit run metadata, locked dependency versions, and direct geospatial export modules. With these additions, the workflow can move from a high-quality analytical application to a fully auditable, production-grade geospatial processing pipeline.
