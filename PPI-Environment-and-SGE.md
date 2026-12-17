# PPI Environment & SGE

## Python Environments on PPI

Always use `python3` (no `python`). Without sourcing one of these, system Python 3.6 runs and fails.

| Environment | Python & Main Packages | Activate | Used for |
| --- | --- | --- | --- |
| Module Python | 3.10.3 (`fou-modules/python/3.10.3`): numpy 1.26.4, netCDF4 1.6.5, xarray | `source ~/etc/profile_rhel8_python.sh` | NORA3 6-hourly and daily steps, most scripts |
| `uv` venv `~/venvs/anemoi` | 3.13 (via `uv`): anemoi-datasets 0.5.52, zarr 3.4.2, xarray, netCDF4, numpy 2.5, pytest | `source ~/etc/profile_anemoi.sh` (or `source ~/venvs/anemoi/bin/activate`) | Zarr/anemoi steps (`make_zarr.py`, `anemoi-datasets` CLI), Python ≥ 3.12 |

* **Rebuild anemoi venv:** `env/setup_anemoi_venv.sh [path]` (uses `env/requirements-anemoi.txt`; override Python version with `NORA3_ANEMOI_PYTHON`).
* **`uv` tips:** Installed at `~/.local/bin/uv`. Clear cache periodically with `uv cache prune`. Set `UV_LINK_MODE=copy` when cache and venv are on different filesystems.
* **Inodes:** Keep venvs in home (75 GB quota, no file limit), never on Lustre. Temporary files still go to Lustre (`TMPDIR`).

## Never Use `/tmp`

* `/tmp` on PPI login nodes is part of the small root disk (54 GB on `ppi-r8login-b2`) and is shared across all users.
* Default scratch area: `/lustre/storeB/project/metkl/klinogrid/tmp/`.
* `pytest`: pass `--basetemp=/lustre/storeB/project/metkl/klinogrid/tmp/pytest_<repo>`.

## SGE Batch Job Template

```bash
#$ -P NVE-Flom
#$ -q research-r8.q
#$ -pe shmem-1 1
#$ -S /bin/bash
#$ -l h_rss=2G,mem_free=2G,h_data=2G     # keep memory small
#$ -t 1-N                                 # array job
#$ -tc 25                                 # at most 20-30 jobs at a time
#$ -o /dev/null                           # script writes its own log
```

* Test one task first (`qsub -t 709 script.sh`), then submit all.
* Memory pitfalls fixed in this repo:
  * `MALLOC_ARENA_MAX=2`, Zarr worker/concurrency limits, `*_NUM_THREADS=1` (`load` uses ~1.6 GB).
  * Open netCDF4 files per read and set small chunk cache (`set_var_chunk_cache(size=1 MiB, nelems=1)`) on output variables.

## SSH Aliases

* Use only RHEL8 login nodes `ppi-r8login-{a1,a2,b1,b2}.int.met.no`.
* Laptop alias: `r8bk2` = `klinogrid@ppi-r8login-b2.int.met.no`.
* Keep `~/.ssh/config` at `chmod 600` (`umask 002` makes it group-writable and SSH will refuse it).
