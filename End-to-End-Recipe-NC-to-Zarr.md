# End-to-End Recipe: NORA3 NetCDF → Daily Zarr

**Input:** `/lustre/storeB/project/fou/om/WINDSURFER/HM40h12/netcdf/YYYY/MM/DD/HH/fcYYYYMMDDHH_LLL_fp.nc` (read-only)  
**Output:** `/lustre/storeB/project/metkl/klinogrid/archive/nora3/{6hourly,daily,zarr}`  
**Scratch:** `/lustre/storeB/project/metkl/klinogrid/tmp` (never `/tmp`)

Every stage runs as SGE array jobs; each job writes its own log, and checks follow every stage.

---

## 0. Setup (once)

Gets the code and both Python environments. Module Python (3.10) runs stages 1 and 2. The Zarr stage needs Zarr 3 (Python ≥ 3.12), so it uses a dedicated `uv` venv (`anemoi-datasets 0.5.52`, `zarr 3.4.2`).

```bash
git clone [https://github.com/cristianlussana/NORA3_postproc](https://github.com/cristianlussana/NORA3_postproc) ~/projects/NORA3_postproc
cd ~/projects/NORA3_postproc
cp env/profile_rhel8_python.sh ~/etc/            # Python 3.10 module (6-hourly, daily)
command -v uv || curl -LsSf [https://astral.sh/uv/install.sh](https://astral.sh/uv/install.sh) | sh
env/setup_anemoi_venv.sh                         # ~/venvs/anemoi (Zarr steps)
cp env/profile_anemoi.sh ~/etc/