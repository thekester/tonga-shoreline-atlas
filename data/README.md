# Data notes

See the [data dictionary](../DATA.md) for the site catalogue, the per-site transects and FES2022b-corrected series, and the geometry decision records. The [v1.1 release](https://github.com/thekester/tonga-shoreline-atlas/releases/tag/v1.1) contains the full archive.

## `tonga-reviewed-sandy-bands.geojson`

A FeatureCollection of 304 user-reviewed beach-band polygons. It contains 221 manually digitized features and 83 OSM-derived features. Each feature has a `site_id`, `island`, `category`, `review_method`, and `geometry_source` property. The FeatureCollection metadata records the 14 excluded site IDs and counts.

The collection includes WGS 84 longitude/latitude coordinates (EPSG:4326). Geometry represents the mapped sandy-beach band reviewed in satellite imagery; it is not a CoastSat shoreline or transect.

## `tonga-osm-beach-candidates.geojson`

The initial screening inventory of 94 OSM beach features: 90 polygons and 4 points. Candidate tags are search hints only. The review outcome is recorded in the reviewed GeoJSON metadata and summary.

## `tonga-review-summary.json`

Counts for the original candidate inventory and completed review. The 14 excluded sites include the candidates not accepted during review.
