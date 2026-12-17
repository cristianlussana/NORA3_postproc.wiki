# NORA3_postproc Wiki

Personal quick-reference wiki for reproducing, updating, and checking the **NORA3 → 6-hourly → daily NetCDF → daily Zarr** pipeline on PPI (MET Norway).

* **GitHub Repo:** `https://github.com/cristianlussana/NORA3_postproc` (commit `5f40521` or later)
* **Local Repo on PPI:** `/home/klinogrid/projects/NORA3_postproc` (`~/projects/NORA3_postproc`) — holds `domain.json`, `scripts/`, `env/`, and `tests/`
* **PPI Login:** `ssh r8bk2` (`klinogrid@ppi-r8login-b2.int.met.no`)
* **Golden Rules:**
  * Always use `python3` (no `python` on PPI).
  * **Never use `/tmp`.** Scratch goes to `/lustre/storeB/project/metkl/klinogrid/tmp/`.
  * Source the right environment before running anything (`profile_rhel8_python.sh` for stages 1–2, `profile_anemoi.sh` for stage 3).

## Data Pipeline at a Glance

| Stage | Path | Size / Count | Environment |
| --- | --- | --- | --- |
| NORA3 source (read-only) | `/lustre/storeB/project/fou/om/WINDSURFER/HM40h12/netcdf/YYYY/MM/DD/HH/fcYYYYMMDDHH_LLL_fp.nc` | — | — |
| 6-hourly archive | `/lustre/storeB/project/metkl/klinogrid/archive/nora3/6hourly` | 4.6 TB | Module Python 3.10 |
| Daily NetCDF | `/lustre/storeB/project/metkl/klinogrid/archive/nora3/daily` | 3.4 TB (4,740 monthly files) | Module Python 3.10 |
| Daily Zarr v3 | `/lustre/storeB/project/metkl/klinogrid/archive/nora3/zarr/daily/<def>/nora3-3km-daily-<def>-<Y0>-<Y0+9>-v1.zarr` | 4.1 TiB (7,563 files, 21 stores) | `~/venvs/anemoi` (Python 3.13) |

## Grid & Day Definitions

* **Grid:** 3 km NORA3 cropped to MET Nordic + 200 km (`1086 × 886 = 962,196` points). Defined in `~/projects/NORA3_postproc/domain.json`.
* **Day definitions:** Each date is stamped `00 UTC` of the label day:
  * `0606`: D−1 06 → D 06 UTC (labelled by end date, as in seNorge; starts 1961-01-02)
  * `1818`: D−1 18 → D 18 UTC (labelled by end date, as in seNorge; starts 1961-01-02)
  * `0000`: calendar day D (starts 1961-01-01)
* **Daily aggregation rules:** Sums skip the first stamp; means and extremes use the four 6-hour periods inside the day (`s1..s4`); instantaneous fields use the trapezoidal rule over the five 6-hourly stamps (weights `1/8, 1/4, 1/4, 1/4, 1/8`).

## Quick Links

* [[End-to-End Recipe (NC to Zarr)|End-to-End-Recipe-NC-to-Zarr]] — Full build from scratch
* [[Updating for New NORA3 Data|Updating-When-New-NORA3-Arrives]] — Adding new months
* [[Zarr Variables & Format|Zarr-Variables-and-Format]] — All 52 variables, chunks, stats, and `make_zarr.py` CLI
* [[PPI Environment & SGE|PPI-Environment-and-SGE]] — Python envs, `uv`, SGE headers, memory rules
* [[Troubleshooting & Logs|Troubleshooting-and-Logs]] — Fixing failed jobs and Zarr chains
* [[WeatherGenerator & Open Items|WeatherGenerator-and-Open-Items]] — Downstream links and commit history
````[cite: 1, 2, 3, 4]

