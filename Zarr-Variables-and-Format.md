# Zarr Variables & Format

Every NORA3 daily Zarr store (day definitions `0606`, `1818`, and `0000`, all decades `1961–2030`) holds the same **52 variables** on the 3 km grid (`962,196` points).

Each date is stamped `00 UTC` of the label day:
* `0606`: D−1 06 → D 06 UTC
* `1818`: D−1 18 → D 18 UTC
* `0000`: calendar day D

## Variables (52 total)

| Zarr name | Description | Units | Daily value | Role |
| --- | --- | --- | --- | --- |
| `t2m` | 2 m temperature, daily mean | K | Mean of the 24 hourly values | Data |
| `mx2t` | 2 m temperature, daily maximum | K | Maximum of the four 6-hour maxima | Data |
| `mn2t` | 2 m temperature, daily minimum | K | Minimum of the four 6-hour minima | Data |
| `tp` | Total precipitation | kg m⁻² (= mm) | Sum of the four 6-hour sums | Data |
| `sf` | Solid precipitation (snow + graupel + hail) | kg m⁻² | Sum of the four 6-hour sums | Data |
| `fg10` | 10 m wind gust, daily maximum | m s⁻¹ | Maximum of the four 6-hour maxima | Data |
| `ssrd` | Surface downwelling shortwave radiation | J m⁻² | Sum of the four 6-hour sums | Data |
| `strd` | Surface downwelling longwave radiation | J m⁻² | Sum of the four 6-hour sums | Data |
| `e` | Water evaporation amount (NORA3 sign convention) | kg m⁻² | Sum of the four 6-hour sums | Data |
| `es` | Snow sublimation amount (NORA3 sign convention) | kg m⁻² | Sum of the four 6-hour sums | Data |
| `msl` | Mean sea level pressure | Pa | Trapezoidal mean of the five 6-hourly values | Data |
| `sp` | Surface pressure | Pa | Trapezoidal mean | Data |
| `q2m` | 2 m specific humidity | kg kg⁻¹ | Trapezoidal mean | Data |
| `tcc` | Total cloud cover | 1 (fraction) | Trapezoidal mean | Data |
| `tcwv` | Total column water vapour | kg m⁻² | Trapezoidal mean | Data |
| `sd` | Snow water equivalent | kg m⁻² | Trapezoidal mean | Data |
| `u10` | 10 m eastward wind | m s⁻¹ | Trapezoidal mean | Data |
| `v10` | 10 m northward wind | m s⁻¹ | Trapezoidal mean | Data |
| `si10` | 10 m wind speed | m s⁻¹ | Trapezoidal mean | Data |
| `wdir10` | 10 m wind direction, blowing from, clockwise from north | degree | Direction of the daily mean `u10`, `v10` | Data; **circular, keep out of training channels** |
| `z_500`, `z_700`, `z_850`, `z_925` | Geopotential at 500, 700, 850, 925 hPa | m² s⁻² | Trapezoidal mean | Data |
| `t_500`, `t_700`, `t_850`, `t_925` | Air temperature at the four levels | K | Trapezoidal mean | Data |
| `r_500`, `r_700`, `r_850`, `r_925` | Relative humidity at the four levels | 1 (fraction) | Trapezoidal mean | Data |
| `u_500`, `u_700`, `u_850`, `u_925` | Eastward wind at the four levels | m s⁻¹ | Trapezoidal mean | Data |
| `v_500`, `v_700`, `v_850`, `v_925` | Northward wind at the four levels | m s⁻¹ | Trapezoidal mean | Data |
| `w_500`, `w_700`, `w_850`, `w_925` | Upward air velocity at the four levels | m s⁻¹ | Trapezoidal mean | Data |
| `z` | Surface geopotential (orography × g) | m² s⁻² | Constant | Geoinfo |
| `lsm` | Land-sea mask (1 = land, 0 = sea) | 1 | Constant | Geoinfo |
| `cos_julian_day`, `sin_julian_day` | Day of year as cosine and sine | 1 | Computed by anemoi | Forcing (source only) |
| `cos_latitude`, `sin_latitude` | Latitude as cosine and sine | 1 | Computed by anemoi | Forcing (source only) |
| `cos_longitude`, `sin_longitude` | Longitude as cosine and sine | 1 | Computed by anemoi | Forcing (source only) |

Sums and extremes combine the four 6-hour periods inside the day. Instantaneous fields use the trapezoidal rule over the five 6-hourly values at the window start, +6 h, +12 h, +18 h, and end, with weights `1/8, 1/4, 1/4, 1/4, 1/8`. Pressure-level names are `<field>_<hPa>`. Units match the daily NetCDF files.

## Storage & Statistics

* **Format:** Zarr v3, sharded.
* **Chunking:** `(1, 52, 1, 240549)`, 10 dates per shard file.
* **Compression:** Blosc zstd level 3 with bitshuffle (`lz4` was tested and rejected).
* **Read speed:** 0.8–1.5 s per date (Lustre ~0.6 GB/s).
* **Statistics:** Common `1961–2025` normalization statistics are written into every store via `make_zarr.py stats` (combined exactly with population variance). Each store also keeps its own statistics as `decade_*`. Anemoi `concat` takes statistics from the first store.
* **Sanity values:** All 21 stores `CHECK OK`; `t2m` mean 276.4 K, sd 8.5 K.

## `scripts/make_zarr.py` Subcommands

* `list`, `recipe`, `paths`, `loaded`, `check`
* `stats [--dry-run]`
* `wg <def> [--dir] [--all]` — prints the WeatherGenerator `anemoi_config` stream (`{dataset: {concat: [...]}}`)
