# Tonga Shoreline Atlas

Tonga Shoreline Atlas provides reviewed sandy beach outlines and satellite-derived shoreline time series for **304 beach sectors in Tonga**. CoastSat extracted shoreline positions from Landsat and Sentinel-2 imagery. FES2022b was used to correct the positions for tide. The corrected observations span **6 July 1999 to 23 December 2026** (UTC).

![Tonga beach sectors and seaward transect bearings grouped by division](figures/tonga-coverage.png)

Each dot represents one reviewed sector. The orientation roses show bearings for transects with corrected observations and no unresolved geometry flag. Land boundaries are from OpenStreetMap via Wambacher and geoBoundaries. [Boundary provenance](https://www.geoboundaries.org/api/current/gbOpen/TON/ADM1/)

## Download version 1.0

The archive contains **5,651 generated transects**, including **5,582 with corrected observations**. Find a sector in the site catalogue and open the directory in its `archive_path`. Each directory contains `transects.geojson`, `series.csv` and `summary.csv`.

| Resource | Contents |
|---|---|
| [Release v1.0](https://github.com/thekester/tonga-shoreline-atlas/releases/tag/v1.0) | Dataset ZIP, reviewed beach outlines, coverage map and checksums |
| [Beach inventory](data/tonga-reviewed-sandy-bands.geojson) | 304 sandy beach outlines, including 221 manually digitized and 83 derived from OpenStreetMap |
| [Site catalogue](data/sites.csv) | Site identifiers, dates, counts and paths within the release archive |
| [Data dictionary](DATA.md) | File structure, CoastSat and FES2022b methods, and quality fields |

## Quality and use

The beach outlines were reviewed on imagery. The shoreline series and trends are provisional satellite estimates. The archive retains **1,802 unresolved automatic geometry flags** and records the four transect geometry approvals for one site on ʻEua. Of those four, one has no corrected observations. Check transect direction, geometry and observation coverage before interpreting individual trends. [ʻEua geometry decisions](data/tonga-eua-transect-qc-decisions.json)

## Citation and credits

Avenel, T. (2026). *Tonga Shoreline Atlas, tide-corrected shoreline time series* (Version 1.0) [Data set]. [GitHub release](https://github.com/thekester/tonga-shoreline-atlas/releases/tag/v1.0)

Shorelines were extracted with CoastSat by Kilian Vos and colleagues. [CoastSat paper](https://doi.org/10.1016/j.envsoft.2019.104528)

The FES2022 Tide product was funded by CNES, produced by LEGOS, NOVELTIS and CLS and made freely available by AVISO.

CNES (2024). *FES2022 (Finite Element Solution) Tidal model* (Version 2024) [Data set]. CNES. [DOI 10.24400/527896/A01-2024.004](https://doi.org/10.24400/527896/A01-2024.004)

The beach inventory contains data © OpenStreetMap contributors under ODbL 1.0. Théophile Avenel’s original contributions to the results, documentation and map are available under CC BY 4.0. [License scope](LICENSES.md) · [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)
