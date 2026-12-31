# llj-direction

Low-level jets (LLJs) in ARCO ERA5 over the Northeast US and surroundings: identified with the modified Bonner criterion of Oliveira et al. (2018), split into contiguous regions of similar wind direction with scikit-image, with the IVT and ERA5 precipitation inside them. Example cases: the 16-17 Jan 2022 Buffalo, NY storm and the 13-15 Mar 2023 Boston, MA storm.

## Files

- `llj_direction.ipynb`: the whole workflow (read ERA5, identify jets, group by direction, catalog, IVT and precipitation, figures). It is saved with the outputs of a run in the `py3` environment.
- `output/`: the figures (PNG) and tables (CSV) of that run. Rerunning the notebook overwrites them.
- `environment.yml`: a fallback conda environment, only needed if `py3` is not an option.

## Running

Use a Jupyter kernel from the `py3` environment (`/data/NASA/a/snesbitt/mambaforge/envs/py3`). Tested there on 2026-12-31: Python 3.11.0, numpy 1.26.4, xarray 2026.2.0, zarr 3.1.5, gcsfs 2024.2.0, scikit-image 0.20.0, matplotlib 3.7.1, cartopy 0.21.1. It also runs on Python 3.12 with numpy 2.5, pandas 3.1, scikit-image 0.26 and cartopy 0.26. If `py3` is not registered as a kernel yet:

    /data/NASA/a/snesbitt/mambaforge/envs/py3/bin/python -m ipykernel install --user --name py3

The first run needs internet: ERA5 comes from `gs://gcp-public-data-arco-era5` (anonymous access, 1 to 2 s per analysis time, so 3 to 4 minutes for the two cases) and cartopy fetches Natural Earth map lines if they are not cached yet. Later runs read the regional subsets from `DATA_DIR` and take about a minute. Memory use stays below about 2 GB.

`DATA_DIR` is the first usable of `$LLJ_DATA_DIR`, `/data/scratch/a/snesbitt/llj-direction` and `./data`. It holds the regional ERA5 subsets and the gridded results, about 60 MB per case.

## What to change (configuration cell)

| Setting | Meaning |
|---|---|
| `DOMAIN`, `STEP_H`, `CASES` | box, hours between analyses, and per case: period, `focus` time, `panels` times, city marker |
| `CRITERIA`, `MAIN_CRITERION` | `"onk18"` (default): wind-speed maximum of at least `V_MIN` within `Z_NOSE_MAX` above ground, falling by at least `DV_MIN` to the first minimum aloft or to `Z_FALLOFF_TOP` (Oliveira et al. 2018, a modified Bonner 1968 criterion 1). `"speed"` (optional): strongest wind between the surface and `P_TOP` is at least `V_MIN`; add it to `CRITERIA` to compare |
| `DIR_FROM` | direction of the wind at the jet `"nose"`, or of the surface-to-`P_TOP` `"layer"` mean wind |
| `GROUPINGS`, `MAIN_GROUPING` | `"bins"`: fixed compass sectors. `"meanwind"`: regions grown from jet cores, every pixel within `DIR_HALF_WIDTH` of the region's own mean wind |
| `DIR_HALF_WIDTH` | 22.5 gives 8 sectors of +/-22.5 deg about N, NE, ... (N is -22.5 to 22.5); 11.25 gives 16 |
| `MIN_AREA_KM2`, `CONNECTIVITY` | smallest region kept; 8- or 4-neighbor connectivity |

## Outputs

`output/llj_regions_<case>.csv` has one row per region, time, criterion and grouping:

| Column | Meaning |
|---|---|
| `sector`, `dir_mean`, `dir_dev_max` | compass sector and direction (deg, blowing from) of the region's area-weighted mean wind; largest departure of a pixel from it |
| `speed_max`, `speed_mean` | peak and mean jet speed (m/s) |
| `z_nose_mean`, `p_nose_mean`, `falloff_mean` | mean nose height (m above ground) and pressure (hPa); mean speed decrease above the nose (m/s) |
| `bonner_cat` | Bonner category at the jet core: 1 (at least 12 m/s with 6 m/s falloff), 2 (16 and 8), 3 (20 and 10) |
| `ivt_mean`, `ivt_max`, `ivt_dir` | mean and peak IVT in the region (kg m-1 s-1) and direction the mean vapor flux comes from (deg) |
| `precip_mean`, `precip_max`, `precip_km3` | ERA5 precipitation of the hour ending at `time`: region mean and peak (mm/h) and volume over the region (km3) |
| `area_km2`, `lat_mean`, `lon_mean`, `lat_core`, `lon_core` | region area, area-weighted center, and position of the strongest point |

`output/llj_hourly_<case>.csv` has one row per hour: `jet_area_pct` (share of the domain that meets the jet criterion), `ivt_jet` and `ivt_domain` (area-weighted mean IVT inside the jet columns and over the domain), `precip_jet` and `precip_domain` (mean precipitation rate, mm/h), `precip_km3_jet` and `precip_km3_domain` (precipitation volume of that hour). Here "jet" means every column that meets the criterion, before small regions are dropped.

`DATA_DIR/llj_<case>_<criterion>.nc` holds the gridded jet mask, nose speed, direction, height, pressure, falloff, Bonner category, IVT, precipitation and the label images `regions_bins` and `regions_meanwind` (0 = no region; `region` in the CSV is the label at that time).

Figures per case: the two groupings at the focus time, a six-panel time sequence, a time-direction diagram of region area by sector, and IVT and precipitation with the jet outlines plus hourly in-jet and domain means.

## Method notes

- IVT is the magnitude of ERA5's vertically integrated eastward and northward water-vapor fluxes (whole column, computed by ECMWF on model levels). At 2022-01-17 06 UTC it agrees with a 1000-300 hPa pressure-level integral to a mean absolute difference of 5 kg m-1 s-1.
- Precipitation is ERA5 `total_precipitation`, the accumulation over the hour ending at each time, so it lags the instantaneous jet analysis by half an hour on average.
- Pressure levels are 25 hPa apart below 750 hPa (roughly 200 to 250 m), so shallow boundary-layer jets are resolved coarsely.
- Levels below the model surface are excluded with the surface pressure; heights above ground use the model's surface geopotential.
- Labels are per time. Region numbers are not tracked from one hour to the next.
