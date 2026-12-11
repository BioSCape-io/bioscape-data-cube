# BioSCape Cape Peninsula 5 m data cube

Builds a single analysis-ready [Zarr](https://zarr.dev) cube of the 2023 NASA/SANSA
BioSCape airborne products over the **Cape Peninsula, South Africa**, on the shared
BioSCape L3 5 m grid. The cube stacks:

| Zarr group | Source product | DOI / ORNL DAAC ID | What is kept |
|---|---|---|---|
| `reflectance` | AVIRIS-NG L3 Resampled Reflectance Mosaics, V2 | [10.3334/ORNLDAAC/2427](https://doi.org/10.3334/ORNLDAAC/2427) | All 425 bands of `reflectance` and `uncertainty` (int16, scale 1e-4) + a `good_band` mask, plus `slope`, `aspect`, `cosine_i`, `to_sun_zenith`, `solar_phase`, `utc_time`, `scene_id` |
| `fractional_cover` | AVIRIS-NG L3 Fractional Cover and Uncertainty, V1 | ORNL DAAC 2538 | PV / NPV / soil-rock fractions + uncertainty |
| `traits` | Foliar Trait Maps from AVIRIS-NG | ORNL DAAC 2521 | 20 foliar traits (mean + uncertainty) and 11 spectral indices |
| `structure` | LVIS L3 Surface Elevation and Canopy Height, NN gridding, V1 | [10.3334/ORNLDAAC/2526](https://doi.org/10.3334/ORNLDAAC/2526) | Ground elevation, canopy height and any other bands in the files |

Sidecar tables (GeoParquet) hold cube values extracted at the BioSCape vegetation plots.

## Extent and grid

* **Area of interest:** Cape Peninsula only, from Signal Hill to Cape Point, about
  18.30 to 18.56 °E and 34.36 to 33.88 °S (about 24 × 53 km, or 4,800 × 10,600 pixels).
  It is defined in `aoi/cape_peninsula.geojson`.
* **Grid:** the native BioSCape L3 grid, Hartebeesthoek94 / ZAF BSU Albers 25E (EPSG:9221),
  5 m, with `easting` / `northing` coordinates. Products are snapped to this grid. Nothing is
  resampled unless the grid check in the notebook (section 3) finds a misalignment, and then
  only by nearest neighbour.
* **Time:** a single campaign snapshot (22 Oct to 26 Nov 2023). The Peninsula flightlines are
  mostly from 9 Nov 2023. Per-pixel acquisition time and scene ID are stored, so there is no
  time axis.
* **Size:** reflectance plus uncertainty is about 170 GB as float32, or about 85 GB as int16
  before compression. All other layers together are about 12 GB.

## Requirements

The notebook is written for the **BioSCape SMCE** (JupyterHub on AWS `us-west-2`). That is
the same region as the ORNL DAAC cloud bucket `ornl-cumulus-prod-protected`, so files are
read in place over S3 and nothing is downloaded.

* An [Earthdata Login](https://urs.earthdata.nasa.gov/) account. Set it in `~/.netrc` or in
  the `EARTHDATA_USERNAME` / `EARTHDATA_PASSWORD` environment variables.
* A writable S3 prefix for the output. On the SMCE this is your user bucket: see the
  [S3 user storage guide](https://bioscape-smce-user-guide.readthedocs.io/en/latest/notebooks/s3_user_storage_access.html).
  A local path also works for testing.
* The Python environment in `environment.yml`.

```bash
conda env create -f environment.yml
conda activate bioscape-cube
jupyter lab notebooks/build_cape_peninsula_cube.ipynb
```

## Workflow (`notebooks/build_cape_peninsula_cube.ipynb`)

1. **Configure:** the AOI, output location, product list and chunk sizes.
2. **Find granules:** `earthaccess.search_data` for each product, clipped to the AOI bounding
   box. Granule IDs are written to a provenance manifest (`manifest.csv`).
3. **Inspect one tile per product:** compare CRS, pixel size, grid origin, nodata and variable
   names against the reflectance tile. This step decides whether a product can be written
   directly or has to be snapped to the grid.
4. **Define the target grid:** the AOI bounds in EPSG:9221, snapped outward to the 5 m grid
   origin of the L3 tiles.
5. **Create empty Zarr groups:** a lazy template per product on the full AOI grid, with
   encoding and CF metadata, written with `compute=False`.
6. **Fill tile by tile:** each tile is opened from S3, cropped to the AOI, aligned to the grid
   and written into its region of the store. The loop is restartable: finished tiles are
   logged and skipped on a rerun.
7. **Consolidate metadata** and reopen the cube.
8. **Validate:** coverage maps per layer, value histograms, spectra at plots, and canopy height
   compared with reflectance-derived NDVI.
9. **Extract plot values:** cube values at the BioSCape vegetation plots (ORNL DAAC 2536) are
   written to `plots_cube_values.parquet`.

## Known issues to check on the first run

* **Grid alignment of traits and fractional cover:** the LVIS L3 product is documented as
  sharing the reflectance mosaic grid. For the other two this is not documented, and
  section 3 checks it.
* **Tile counts:** the catalog text gives 807 reflectance tiles but 870 fractional-cover tiles.
  Products are matched by footprint, not by tile count.
* **Collection lookup:** DOIs for ORNL 2521 and 2538 were not confirmed, so the notebook
  falls back to a keyword search for those collections.
* **Seams:** adjacent flightlines differ in date and illumination. Keep `scene_id` and
  `solar_phase` in analyses and treat seams as a possible confound.
* **Water and urban pixels:** traits and fractional cover are not meaningful there. Mask with
  NDVI or fractional cover before ecological analyses.

## Background

* [BioSCape workshop tutorials](https://ornldaac.github.io/bioscape_workshop_sa/). The
  `earthaccess`, `s3fs`/`rioxarray` and `xvec` patterns here are adapted from the LVIS,
  Field-AVNG and invasive-species notebooks.
* [BioSCape SMCE user guide: data access](https://bioscape-smce-user-guide.readthedocs.io/en/latest/notebooks/data_access.html)
* [AVIRIS-NG L3 mosaic V2 user guide](https://daac.ornl.gov/BIOSCAPE/guides/BioSCape_ANG_V02_L3_RFL_Mosaic.html)
* [NASA BioSCape on the AWS Open Data registry](https://registry.opendata.aws/nasa-bioscape/)

All source data are CC-BY 4.0. Cite each product's DOI when you use the cube.
