# NetCDF Variables & Format (6-hourly & Daily)

Reference for the two intermediate NetCDF archives produced before Zarr conversion:

* **6-hourly archive:** `/lustre/storeB/project/metkl/klinogrid/archive/nora3/6hourly` (4.6 TB)
  * One surface (`sfc`) and one pressure-level (`pl`) file every 6 hours (`00, 06, 12, 18 UTC`), 1961–2026.
  * Each step `T` combines two forecast runs: hourly values from run `T−12h` (leads `+7..+9`) and run `T−6h` (leads `+4..+6`); accumulated fields de-accumulated as `[acc(+9)−acc(+6)]` of run `T−12h` plus `[acc(+6)−acc(+3)]` of run `T−6h`; instantaneous values from run `T−6h`, lead `+6`.
  * Winds rotated to true eastward/northward; total cloud cover derived where NORA3 lacks it (`2010-08` to `2012-01`).
  * Static fields (`latitude`, `longitude`, surface `z`, `lsm`, grid bearing) are stored separately in `nora3_invariant.nc` (created by `scripts/make_invariant.py`).
* **Daily archive:** `/lustre/storeB/project/metkl/klinogrid/archive/nora3/daily` (3.4 TB, 4,740 monthly files)
  * Three day definitions:
    * `0606`: `(D−1 06 UTC, D 06 UTC]`, labelled by **end date** `D` (MET Norway / Frost / seNorge convention).
    * `1818`: `(D−1 18 UTC, D 18 UTC]`, labelled by **end date** `D` (MET Norway / Frost / seNorge convention).
    * `0000`: `(D 00 UTC, D+1 00 UTC]`, labelled by **start date** `D` (calendar day D); exact window in `time_bnds`.
  * Monthly files include `latitude`, `longitude`, `time_bnds`, `x`, `y`, and `projection_lambert`.
* **Grid:** 3 km NORA3 cropped to MET Nordic + 200 km (`y = 1086`, `x = 886`, `962,196` points; crop `y[175:1261] x[3:889]`), defined in `/home/klinogrid/projects/NORA3_postproc/domain.json`.
* **Conventions:** CF-1.8, ERA5 variable names/units (wind as east/north components, `wdir10` blowing FROM clockwise from true north).

---

## 1. 6-hourly Variables

### Surface (`sfc`)
Verified against `ncdump -h 6hourly/sfc/1972/01/nora3_sfc_1972013112.nc`:

| Name | Description | Units | `cell_methods` / Window | Mantissa bits |
| --- | --- | --- | --- | --- |
| `t2m` | 2 m temperature, mean over 6 hourly values `T−5h..T` | K | `time: mean (interval: 1 hour)` | 14 |
| `mx2t` | Maximum 2 m temperature in `(T−6h, T]` | K | `time: maximum` | 14 |
| `mn2t` | Minimum 2 m temperature in `(T−6h, T]` | K | `time: minimum` | 14 |
| `fg10` | Maximum 10 m wind gust in `(T−6h, T]` | m s⁻¹ | `time: maximum` | 12 |
| `tp` | Total precipitation in `(T−6h, T]` | kg m⁻² | `time: sum` | 12 |
| `sf` | Solid precipitation (snow+graupel+hail) in `(T−6h, T]` | kg m⁻² | `time: sum` | 12 |
| `ssrd` | Surface downwelling shortwave radiation in `(T−6h, T]` | J m⁻² | `time: sum` | 12 |
| `strd` | Surface downwelling longwave radiation in `(T−6h, T]` | J m⁻² | `time: sum` | 12 |
| `e` | Water evaporation amount in `(T−6h, T]`, NORA3 sign convention | kg m⁻² | `time: sum` | 12 |
| `es` | Snow sublimation amount in `(T−6h, T]`, NORA3 sign convention | kg m⁻² | `time: sum` | 12 |
| `msl` | Mean sea level pressure | Pa | `time: point` (at `T`) | 16 |
| `sp` | Surface pressure | Pa | `time: point` (at `T`) | 16 |
| `q2m` | 2 m specific humidity | kg kg⁻¹ | `time: point` (at `T`) | 12 |
| `tcc` | Total cloud cover | 1 | `time: point` (at `T`) | 12 |
| `tcwv` | Total column water vapour (NORA3 metadata said `'m'`; values are `kg m-2`) | kg m⁻² | `time: point` (at `T`) | 12 |
| `sd` | Snow water equivalent | kg m⁻² | `time: point` (at `T`) | 12 |
| `u10` | 10 m eastward wind (positive towards east) | m s⁻¹ | `time: point` (at `T`) | 12 |
| `v10` | 10 m northward wind (positive towards north) | m s⁻¹ | `time: point` (at `T`) | 12 |
| `si10` | 10 m wind speed | m s⁻¹ | `time: point` (at `T`) | 12 |
| `wdir10` | 10 m wind direction (blowing FROM, clockwise from true north) | degree | `time: point` (at `T`) | 12 |

### Pressure Levels (`pl`)
4-D variables `(time, pressure_level, y, x)` with `pressure_level = 500, 700, 850, 925` hPa (flattened to `<field>_<hPa>` in Zarr). Verified against `ncdump -h 6hourly/pl/1972/01/nora3_pl_1972012000.nc`:

| NetCDF name | Zarr names | Description | Units | `cell_methods` | Mantissa bits |
| --- | --- | --- | --- | --- | --- |
| `z` | `z_500`, `z_700`, `z_850`, `z_925` | Geopotential | m² s⁻² | `time: point` (at `T`) | 14 |
| `t` | `t_500`, `t_700`, `t_850`, `t_925` | Air temperature | K | `time: point` (at `T`) | 14 |
| `r` | `r_500`, `r_700`, `r_850`, `r_925` | Relative humidity (fraction) | 1 | `time: point` (at `T`) | 12 |
| `u` | `u_500`, `u_700`, `u_850`, `u_925` | Eastward wind (positive towards east) | m s⁻¹ | `time: point` (at `T`) | 12 |
| `v` | `v_500`, `v_700`, `v_850`, `v_925` | Northward wind (positive towards north) | m s⁻¹ | `time: point` (at `T`) | 12 |
| `w` | `w_500`, `w_700`, `w_850`, `w_925` | Upward air velocity (positive upwards) | m s⁻¹ | `time: point` (at `T`) | 12 |

---

## 2. Daily Variables (`0000`, `0606`, `1818`)

### Surface (`sfc`)
Verified against `ncdump -h daily/0000/sfc/1990/nora3_daily_0000_sfc_199001.nc`:

| Name | Description | Units | `aggregation_rule` | Daily computation | Mantissa bits |
| --- | --- | --- | --- | --- | --- |
| `t2m` | Daily mean 2 m temperature | K | `mean4` | Mean of the four 6-hour means (= 24 hourly values) | 14 |
| `mx2t` | Daily maximum 2 m temperature | K | `max4` | Maximum of the four 6-hour maxima | 14 |
| `mn2t` | Daily minimum 2 m temperature | K | `min4` | Minimum of the four 6-hour minima | 14 |
| `fg10` | Daily maximum 10 m wind gust | m s⁻¹ | `max4` | Maximum of the four 6-hour maxima | 12 |
| `tp` | Daily total precipitation | kg m⁻² | `sum` | Sum of the four 6-hour sums in the day | 12 |
| `sf` | Daily solid precipitation (snow+graupel+hail) | kg m⁻² | `sum` | Sum of the four 6-hour sums in the day | 12 |
| `ssrd` | Daily surface downwelling shortwave radiation | J m⁻² | `sum` | Sum of the four 6-hour sums in the day | 12 |
| `strd` | Daily surface downwelling longwave radiation | J m⁻² | `sum` | Sum of the four 6-hour sums in the day | 12 |
| `e` | Daily water evaporation amount, NORA3 sign (negative = evaporation) | kg m⁻² | `sum` | Sum of the four 6-hour sums in the day | 12 |
| `es` | Daily snow sublimation amount, NORA3 sign convention | kg m⁻² | `sum` | Sum of the four 6-hour sums in the day | 12 |
| `msl` | Daily mean sea level pressure | Pa | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 16 |
| `sp` | Daily mean surface pressure | Pa | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 16 |
| `q2m` | Daily mean 2 m specific humidity | kg kg⁻¹ | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `tcc` | Daily mean total cloud cover | 1 | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `tcwv` | Daily mean total column water vapour (corrected from `'m'`) | kg m⁻² | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `sd` | Daily mean snow water equivalent | kg m⁻² | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `u10` | Daily mean 10 m eastward wind | m s⁻¹ | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `v10` | Daily mean 10 m northward wind | m s⁻¹ | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `si10` | Daily mean 10 m wind speed | m s⁻¹ | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `wdir10` | 10 m wind direction (blowing FROM, clockwise from true north) | degree | `uvdir` | Direction from trapezoidal mean `u10` and `v10` | 12 |

### Pressure Levels (`pl`)
4-D variables `(time, pressure_level, y, x)` with `pressure_level = 500, 700, 850, 925` hPa (flattened to `<field>_<hPa>` in Zarr). Verified against `ncdump -h daily/0606/pl/1978/nora3_daily_0606_pl_197812.nc`:

| NetCDF name | Zarr names | Description | Units | `aggregation_rule` | Daily computation | Mantissa bits |
| --- | --- | --- | --- | --- | --- | --- |
| `z` | `z_500`, `z_700`, `z_850`, `z_925` | Daily mean geopotential | m² s⁻² | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 14 |
| `t` | `t_500`, `t_700`, `t_850`, `t_925` | Daily mean air temperature | K | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 14 |
| `r` | `r_500`, `r_700`, `r_850`, `r_925` | Daily mean relative humidity (fraction) | 1 | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `u` | `u_500`, `u_700`, `u_850`, `u_925` | Daily mean eastward wind (positive towards east) | m s⁻¹ | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `v` | `v_500`, `v_700`, `v_850`, `v_925` | Daily mean northward wind (positive towards north) | m s⁻¹ | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |
| `w` | `w_500`, `w_700`, `w_850`, `w_925` | Daily mean upward air velocity (positive upwards) | m s⁻¹ | `trap` | Trapezoidal rule (weights `1/8, 1/4, 1/4, 1/4, 1/8`) | 12 |

---

## 3. Constant / Invariant Fields (`nora3_invariant.nc`)

Stored separately from the time-varying `sfc` and `pl` files (used as static geoinfo when building the Zarr stores via `aux/nora3_invariant_for_anemoi.nc`):

| Name | Description | Units | Role |
| --- | --- | --- | --- |
| `z` | Surface geopotential (orography × g) | m² s⁻² | Geoinfo (constant) |
| `lsm` | Land-sea mask (`1` = land, `0` = sea) | 1 | Geoinfo (constant) |

* **Zarr note:** The 6 trigonometric forcing variables (`cos_`/`sin_` of `julian_day`, `latitude`, `longitude`) are **not** stored in NetCDF; they are computed by anemoi during Zarr creation.
````[cite: 1, 2, 3, 4]
