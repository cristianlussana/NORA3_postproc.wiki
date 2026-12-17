# End-to-End Recipe: NORA3 NetCDF → Daily Zarr

**Input:** `/lustre/storeB/project/fou/om/WINDSURFER/HM40h12/netcdf/YYYY/MM/DD/HH/fcYYYYMMDDHH_LLL_fp.nc` (read-only)  
**Output:** `/lustre/storeB/project/metkl/klinogrid/archive/nora3/{6hourly,daily,zarr}`  
**Scratch:** `/lustre/storeB/project/metkl/klinogrid/tmp` (never `/tmp`)

Every stage runs as SGE array jobs (1 task = 1 month for processing, 1 year for checks, or 1/10 of a decade store for Zarr `load`); each job writes its own log, and checks follow every stage.

**What is a task?** In Stages 1 and 2, one SGE array task processes **one month**, numbered from `1961-01` (`t = 1`): `t = (YYYY - 1961) * 12 + MM` (so `2020-01` is `(2020 - 1961) * 12 + 1 = 709`, and `2026-10` is `790`). For the check scripts (`submit_check.sh`, `submit_daily_stats.sh`), one task processes **one year**. In Stage 3 (Zarr), each store is split into 10 `load` array tasks (`--parts i/10`).

## 0. Setup (once)

Gets the code and both Python environments. Module Python (3.10) runs stages 1 and 2. The Zarr stage needs Zarr 3 (Python ≥ 3.12), so it uses a dedicated `uv` venv (`anemoi-datasets 0.5.52`, `zarr 3.4.2`).

```bash
git clone [https://github.com/cristianlussana/NORA3_postproc](https://github.com/cristianlussana/NORA3_postproc) ~/projects/NORA3_postproc
cd ~/projects/NORA3_postproc
cp env/profile_rhel8_python.sh ~/etc/            # Python 3.10 module (6-hourly, daily)
command -v uv || curl -LsSf [https://astral.sh/uv/install.sh](https://astral.sh/uv/install.sh) | sh
env/setup_anemoi_venv.sh                         # ~/venvs/anemoi (Zarr steps)
cp env/profile_anemoi.sh ~/etc/
```

---

## 1. 6-hourly Archive (~1 day, 792 tasks)

One surface and one pressure-level file every 6 hours (`00, 06, 12, 18 UTC`), 1961–2026, on the 3 km grid cropped to MET Nordic + 200 km. Each step T combines two forecast runs: sums, means, and extremes over `(T−6 h, T]` and instantaneous values at `T`. Winds are rotated to east/north, total cloud cover is derived where NORA3 lacks it (`2010-08` to `2012-01`), and precision is reduced before compression.

```bash
source ~/etc/profile_rhel8_python.sh
python3 scripts/check_source.py --run 2020-07-01T00     # source OK, winds rotate
python3 scripts/make_invariant.py --date 2020-01-01T00  # lat/lon, z, lsm, grid bearing
qsub -t 709 scripts/submit_6h.sh                        # test: 2020-01
qsub scripts/submit_6h.sh                               # 1961-01 .. 2026-12
python3 scripts/check_archive.py --end 2026-10          # verify all files exist
qsub scripts/submit_check.sh                            # check values, one task per year
```

* Domain crop is in `domain.json` (MET Nordic + 200 km); run `make_domain.py` only to change it.

---

## 2. Daily NetCDF, Three Definitions (~5 h, 790 tasks)

Aggregates the 6-hourly archive to daily values for `0606`, `1818`, and `0000`. Monthly files, one task per month; `submit_daily_stats` then checks every file, day, and window.

```bash
qsub -t 709 scripts/submit_daily.sh                     # test: 2020-01
qsub scripts/submit_daily.sh                            # 1961-01 .. 2026-10
qsub scripts/submit_daily_stats.sh                      # check, one task per year
D=/lustre/storeB/project/metkl/klinogrid/archive/nora3/daily
grep -h "^CHECK" $D/logs/*/nora3_daily_stats_*.log | grep -vc ": OK"   # expect: 0
```

---

## 3. Daily Zarr, 21 Stores (~16 h)

Converts the daily NetCDF files into anemoi Zarr stores: **3 definitions × 7 decades** (`1961–1970` … `2021–2030`; last store ends `2026-10-31`). Each store holds 52 variables (44 daily + `z`, `lsm` + 6 computed forcings), Zarr v3, 10 dates per shard.

Each store is built by three chained jobs:
1. `init`
2. `load --parts i/10` (10 array tasks)
3. `final` (`loaded` check + repair `load --parts 1/1` if needed → `finalise` → `copy --format zarr3 --reshard 10 --block-size 10 --transfers 1` → `check` → move into place)

```bash
source ~/etc/profile_anemoi.sh
scripts/submit_zarr.sh 0606 2021                        # test: one store (~1.5 h)
scripts/submit_zarr_all.sh                              # the other 20, 2 at a time
Z=/lustre/storeB/project/metkl/klinogrid/archive/nora3/zarr
qstat -u $USER | awk '$3 ~ /^z/ {print $5}' | sort | uniq -c   # Eqw = failed
grep -h "^CHECK" $Z/logs/*/*_final.log | awk '{print $NF}' | sort | uniq -c   # expect: 21 OK
python3 scripts/make_zarr.py stats                      # common statistics 1961-2025
python3 scripts/make_zarr.py list                       # 21 done, same stats period
python3 scripts/make_zarr.py wg 0606                    # stream config for WeatherGenerator
```

**Result:** `\$Z/daily/<def>/nora3-3km-daily-<def>-<Y0>-<Y0+9>-v1.zarr` (52 variables, 4.1 TiB, 7,563 files).
````[cite: 3, 4]


