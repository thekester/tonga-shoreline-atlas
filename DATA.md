# Data dictionary

## Beach inventory

`data/tonga-reviewed-sandy-bands.geojson` contains 304 reviewed sandy beach sectors in WGS 84 longitude and latitude. Each feature has a `site_id`. The `name` and `island` fields give the recorded location where available. The `geometry_source` field identifies manually drawn and OpenStreetMap-derived polygons. The polygons describe sandy beach extents from visual review.

## Site catalogue and archive

Join the inventory and `sites.csv` on `site_id`. The catalogue gives each site's division, observation dates, counts and location in the ZIP via `archive_path`. Divisions were assigned using the nearest mapped division to each beach polygon's representative point and are used to group the map. A sector is one processing unit. Nearby sectors can cover parts of the same beach.

`snapshot.json` records the processing snapshot, coverage, counts and SHA-256 hashes for the inventory and the per-site files. The archive includes two geometry decision records in `review/`: four approvals after imagery review at the selected site on ʻEua and a bulk approval of all 1,802 previously unresolved automatic flags.

| Catalogue field | Meaning |
|---|---|
| `first_observation_utc`, `last_observation_utc` | First and last finite corrected positions across the site's transects |
| `transects`, `transects_with_series`, `transects_with_trend` | Counts of generated transects, transects with at least one corrected position and transects with a fitted trend |
| `corrected_observations` | Number of finite corrected transect positions, summed across dates and transects |
| `automatic_geometry_flags`, `geometry_flags_pending` | All original geometry flags, and the subset without a documented manual decision |
| `manual_geometry_validations` | Number of documented manual geometry approvals |
| `bulk_geometry_approvals` | Number of automatic flags approved in bulk for inclusion |

### Per-site files

- `transects.geojson` contains the transect lines in WGS 84 longitude and latitude. The feature ID and `transect_id` match the summary and the column name in the series file. The properties `observations`, `slope` and `trend` summarize each series. `review_required` marks unresolved automatic geometry flags.
- `series.csv` has an acquisition timestamp with its UTC offset in `dates` and one column per transect. Positions are metres along the transect from its origin. Blank cells indicate missing corrected positions. A generated transect can have an entirely blank column and still appear in the geometry and summary.
- `summary.csv` has one record per transect.

| Summary field | Meaning |
|---|---|
| `site_id`, `transect_id` | Site and transect identifiers |
| `trend_m_per_year`, `trend_p_value` | Ordinary least squares trend in metres per year and its nominal p-value |
| `beach_slope_tan_beta`, `slope_lower`, `slope_upper` | Estimated beach-face slope, expressed as the tangent of the slope angle, and bounds from the estimator |
| `n_observations`, `first_observation`, `last_observation` | Number and time span of finite corrected positions |
| `geometry_flag` | Original automatic geometry flag, preserved after manual review |
| `manual_review_status` | `validated_by_user` for the four documented ʻEua geometry approvals and `approved_in_bulk_by_user` for the 1,802 bulk approvals. Blank for unflagged transects. |
| `qc_status` | Geometry review outcome. Unflagged transects use `no_automatic_geometry_flag`. |

## Methods and interpretation

The Tonga workflow used CoastSat and Landsat 5, 7, 8 and 9 and Sentinel-2 scenes from Google Earth Engine. It clipped extracted shoreline fragments to a 30 m buffer around each mapped beach and generated provisional transects at 25 m spacing along a selected reference shoreline. [CoastSat paper](https://doi.org/10.1016/j.envsoft.2019.104528)

The tidal correction adds the modelled FES2022b water level at the acquisition time divided by the estimated beach-face slope to the raw cross-shore position. Tide predictions use one location per site and slopes are estimated per transect. A linear trend requires at least 30 corrected observations spanning three years. [Slope estimation method](https://doi.org/10.1029/2020GL088365)

These are provisional satellite estimates. Check transect direction, geometry and observation coverage before interpreting individual trends. The ʻEua decisions record visual review of four lines, including one line with zero corrected observations. Bulk approvals record dataset inclusion decisions for flagged geometries. The original flags remain available for filtering.

The FES2022 Tide product was funded by CNES, produced by LEGOS, NOVELTIS and CLS and made freely available by AVISO.

CNES (2024). *FES2022 (Finite Element Solution) Tidal model* (Version 2024) [Data set]. CNES. [DOI 10.24400/527896/A01-2024.004](https://doi.org/10.24400/527896/A01-2024.004)
