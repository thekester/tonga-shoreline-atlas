# Tonga Shoreline Atlas

A reviewed inventory of sandy beach bands across Tonga, prepared as the spatial foundation for future CoastSat shoreline analysis.

## Current contents

The reviewed GeoJSON contains **304 accepted beach-band polygons**: 221 manually digitized bands and 83 geometries derived from OpenStreetMap beach features. The review records **14 excluded sites** in the collection metadata. All 94 features in the original OSM screening inventory have a final disposition; candidates not accepted during review were excluded.

The repository currently contains beach-band geometries and review metadata. **Tonga CoastSat shoreline extraction, transects, tide correction and shoreline time series have not yet been processed or published.** No erosion or accretion trends are reported here.

## Files

- `data/tonga-reviewed-sandy-bands.geojson`: the 304 accepted beach-band polygons, with feature-level provenance and review metadata. Excluded site IDs are listed in the collection metadata.
- `data/tonga-osm-beach-candidates.geojson`: the original 94-feature OpenStreetMap screening inventory.
- `data/tonga-review-summary.json`: candidate and review counts.
- `data/README.md`: coordinate reference system, fields and review details.
- `LICENSES.md`: license scope and attribution.

The GeoJSON coordinates use WGS 84 longitude and latitude (EPSG:4326).

## Review and provenance

The initial screening inventory was extracted from the Geofabrik Tonga OpenStreetMap extract on 16 December 2026. OSM beach tags were used to locate candidate areas, not as confirmation that a shoreline is sandy. The final accepted bands include manual delineations and selected OSM-derived geometries. The `geometry_source` field identifies the source for each accepted feature.

The mapped bands describe reviewed sandy-beach extents. They are not CoastSat shorelines, transects, or measurements of shoreline change. The Esri imagery used for visual review is not included in this repository.

## Citation

If you use the reviewed inventory, cite this repository and identify the version or commit used. The repository's citation metadata is in [`CITATION.cff`](CITATION.cff).

OpenStreetMap data (c) OpenStreetMap contributors. The OSM-derived content is available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See [OpenStreetMap's attribution and license page](https://www.openstreetmap.org/copyright).

## Review editor

The reviewed bands can be inspected in the [Tonga sand-band editor](https://coastsat.tavenel.tech/data/tonga/tonga-sand-editor.html).
