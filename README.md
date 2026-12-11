# BioSCape Cape Peninsula 5 m data cube

Builds a single analysis-ready [Zarr](https://zarr.dev) cube of the 2023 NASA/SANSA
BioSCape airborne products over the **Cape Peninsula, South Africa**, on the shared
BioSCape L3 5 m grid. The cube stacks:

| Zarr group | Source product | DOI / ORNL DAAC ID | What is kept |
|---|---|---|---|
| `reflectance` | AVIRIS-NG L3 Resampled Reflectance Mosaics, V2 | [10.3334/ORNLDAAC/2427](https://doi.org/10.3334/ORNLDAAC/2427) | All 425 bands of `reflectance` and `uncertainty` (int16, scale 1e-4) + a `good_band` mask, plus `slope`, `aspect`, `cosine_i`, `to_sun_zenith`, `solar_phase`, `utc_time`, `scene_id` |
| `fractional_cover` | AVIRIS-NG L3 Fractional Cover and Uncertainty, V1 | ORNL DAAC 2538 | PV / NPV / soil-rock fractions + uncertainty |
| `traits` | Foliar Trait Maps from AVIRIS-NG | ORNL DAAC 2521 | 20 PLSR foliar traits (`_mean`, `_sd`, `_in_range`) and 11 spectral indices (`_mean`), mosaicked from per-flightline maps |
| `structure` | LVIS L3 Surface Elevation and Canopy Height, NN gridding, V1 | [10.3334/ORNLDAAC/2526](https://doi.org/10.3334/ORNLDAAC/2526) | `ZG`, `ZT`, `ZH`, `RH25`, `RH50`, `RH75`, `RH95`, `RH100`, `COMPLEXITY` |

Sidecar tables (GeoParquet) hold cube values extracted at the BioSCape vegetation plots.

![The 5 m data cube over the Silvermine/Noordhoek test box](docs/figures/00_data_cube.png)

*The test-box cube: AVIRIS-NG true colour on top, and down the sides one section per data type
(reflectance, fractional cover, LVIS structure, foliar traits). Pins mark the BioSCape vegetation
plots and BioSoundSCape recorders; the panel on the right shows the cube column under each one.*


## Extent and grid

* **Area of interest:** Cape Peninsula only, from Signal Hill to Cape Point, about
  18.30 to 18.56 °E and 34.36 to 33.88 °S (about 24 × 53 km, or 4,800 × 10,600 pixels).
  The bounds are set in the notebook's configuration cell; `aoi/cape_peninsula.geojson` holds
  the same box for mapping.
* **Grid:** the native BioSCape L3 grid, Hartebeesthoek94 / ZAF BSU Albers 25E (EPSG:9221),
  5 m, with `easting` / `northing` coordinates at pixel centres on multiples of 5 m.
  Reflectance, fractional cover and LVIS tiles are already on this grid (checked in section 3)
  and are copied in by array index with no resampling. The foliar trait maps are per-flightline
  UTM rasters at about 5.6 m, so they are reprojected onto the grid by nearest neighbour and
  mosaicked "first valid pixel wins" in acquisition order.
* **Time:** a single campaign snapshot (22 Oct to 26 Nov 2023). The Peninsula flightlines are
  mostly from 9 Nov 2023. Per-pixel acquisition time and scene ID are stored, so there is no
  time axis.
* **Size:** reflectance plus uncertainty is about 170 GB as float32, or about 85 GB as int16
  before compression. All other layers together are about 12 GB.

## Requirements

The notebook is written for the **BioSCape SMCE** (JupyterHub on AWS `us-west-2`). That is
the same region as the ORNL DAAC cloud bucket `ornl-cumulus-prod-protected`, so files are
read in place over S3 and nothing is downloaded.

* An [Earthdata Login](https://urs.earthdata.nasa.gov/) account. The SMCE has no `~/.netrc`
  by default, and its AWS role cannot read `ornl-cumulus-prod-protected` on its own. The
  notebook asks for your login the first time and saves it to `~/.netrc` (`persist=True`);
  after that it logs in silently and refreshes the temporary S3 credentials every 45 minutes.
* On the SMCE hub, run the notebook with the **`global-global-bioscape`** kernel. The default
  kernel does not have `earthaccess`.
* A writable S3 prefix for the output. On the SMCE this is your user bucket: see the
  [S3 user storage guide](https://bioscape-smce-user-guide.readthedocs.io/en/latest/notebooks/s3_user_storage_access.html).
  A local path also works for testing.
* The Python environment in `environment.yml`.

```bash
# only needed outside the SMCE hub
conda env create -f environment.yml
conda activate bioscape-cube
jupyter lab notebooks/build_cape_peninsula_cube.ipynb
```

## Workflow (`notebooks/build_cape_peninsula_cube.ipynb`)

Start with `TEST_RUN = True` (the default). It builds a 4 × 4 km box over Silvermine and Noordhoek (4 vegetation plots, about 18 soundscape recorders)
into `notebooks/work_test/` with every layer (all 425 bands and all 31 trait layers) in about 10 minutes. Set it to `False` for the
whole peninsula.

1. **Configure:** extent, output location, product list, trait list and chunk sizes.
2. **Log in and search:** `earthaccess.search_data` for each product over the AOI. L3 granules
   must contain every expected file (this skips the reflectance tile-index granule). Trait maps
   are grouped per trait. Granule IDs go to `manifest.csv`.
3. **Grid check:** reads the CRS and transform from one granule per product (the reflectance
   netCDF keeps them in its `transverse_mercator` variable) and confirms 5 m pixels on the
   shared grid.
4. **Define the grid:** the AOI snapped outward to the 5 m grid.
5. **Create empty Zarr groups:** a lazy template per product, written with `compute=False`.
   Reflectance and uncertainty are int16 (scale 1e-4, fill -9999) with a `good_band` mask
   (< 400, 1340-1480, 1800-1980 and > 2400 nm flagged, not dropped).
6. **Fill the L3 products tile by tile:** each tile is read from S3 (netCDF groups
   `reflectance`, `uncertainty`, `obs`, `scene_info`, or the COGs) and written to its region of
   the store. **6b** reprojects and mosaics the trait flightlines. Both loops log finished
   items and skip them on a rerun.
7. **Consolidate metadata** and reopen the cube.
8. **Validate:** coverage per layer, quicklook maps, mean spectrum, and NDVI against LVIS RH95.
9. **Extract plot values:** cube values at the BioSCape vegetation plots (ORNL DAAC 2536) are
   written to `plots_cube_values.parquet`.
10. **3-D cube figure:** true colour on top, with a labelled section per data type
    (reflectance, fractional cover, lidar structure, traits) down the sides, saved as
    `docs/figures/00_data_cube.png`.

### Test run results (SMCE hub, December 2026)

| Step | Result |
|---|---|
| Search | 1 tile each of reflectance, fractional cover and LVIS; 31 trait layers from 37 flightline segments |
| Grid check | Reflectance, fractional cover and LVIS on the grid; traits in UTM (reprojected) |
| Reflectance fill | 122 s for one partial tile (about 785 × 936 px × 425 bands × 2 variables) |
| Fractional cover / LVIS fill | 3 s / 2 s |
| Traits | All 31 layers (71 variables), 5 flightlines each, 100 % filled, 9-16 s per layer (about 6.5 min in total) |
| Coverage | 99-100 % for every layer |
| NDVI vs RH95 | Spearman r = 0.53 |
| Plot extraction | 4 plots inside the test box |

## Example visualizations (`notebooks/visualize_cube_examples.ipynb`)

Twelve examples for the Silvermine/Noordhoek test box, each saved to `docs/figures/`. Run the
build notebook first (with `TEST_RUN = True`), then this one. Vegetation plots and soundscape
recorders are drawn on every map with the same numbers as the cube figure.

| # | Figure | What it shows |
|---|--------|---------------|
| 1 | `01_site_spectra.png` | Reflectance spectrum at each plot and recorder |
| 2 | `02_site_fingerprints.png` | Every 2-D layer at every site, clustered |
| 3 | `03_lidar_profiles.png` | RH25 to RH100 canopy profile at each site |
| 4 | `04_map_atlas.png` | Small map of every 2-D layer |
| 5 | `05_false_colour.png` | True colour, colour infrared, SWIR and a trait composite |
| 6 | `06_spectral_diversity.png` | PCA of brightness-normalised spectra and 45 m spectral diversity |
| 7 | `07_correlation_matrix.png` | Spearman correlations between all layers |
| 8 | `08_structure_vs_chemistry.png` | Canopy height against LMA and nitrogen |
| 9 | `09_trait_uncertainty.png` | Trait coefficient of variation and range-mask flags |
| 10 | `10_plot_to_pixel.png` | Field plot cover and height against the cube pixels |
| 11 | `11_soundscape_habitat.png` | Cube values at recorders, grouped by veld age |
| 12 | `12_wavelength_sweep.gif` | Animation through the good bands |

![Spectra at each site](docs/figures/01_site_spectra.png)
![False-colour composites](docs/figures/05_false_colour.png)
![Spectral diversity](docs/figures/06_spectral_diversity.png)
![Structure vs chemistry](docs/figures/08_structure_vs_chemistry.png)
![Wavelength sweep](docs/figures/12_wavelength_sweep.gif)

Notes: LVIS `ZH` and `ZT` are elevations, not canopy height; use `RH95` or `RH100` for height.
Trait values are PLSR estimates from ORNL DAAC 2521; check its user guide for units before
quoting them.

## Known issues

* **Run time:** reflectance reads dominate. At the tested rate the 23 Peninsula reflectance
  tiles could take several hours in one process. Running tiles in parallel (dask or a process
  pool, one tile per worker) is the main speed-up to add.
* **Trait volume:** a full-peninsula search returns about 25,000 trait granules (54 files per
  flightline segment). The search is done once and cached in the manifest.
* **Tile counts:** the catalog text gives 807 reflectance tiles but 870 fractional-cover tiles.
  Products are matched by footprint, not by tile count.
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
