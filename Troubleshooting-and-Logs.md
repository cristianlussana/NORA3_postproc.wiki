# Troubleshooting & Logs

Every job writes a log ending in `exit code 0` when it succeeds. Logs live in per-year folders on Lustre (`logs/YYYY/...`) to avoid huge flat directories.

## 6-hourly / Daily Jobs

Find failed tasks and resubmit only those:

```bash
# Replace <out> with .../archive/nora3/6hourly or .../archive/nora3/daily
grep -L "exit code 0" <out>/logs/*/*.log

# Resubmit specific failed task numbers
qsub -t <n> scripts/submit_6h.sh
# or
qsub -t <n> scripts/submit_daily.sh
```

## Zarr Build Chains

Each Zarr store runs as a chained job (`init` → `load` array → `final`). A failed step exits with code `100`, leaving it in `Eqw` and holding the rest of its chain in `hqw`.

```bash
Z=/lustre/storeB/project/metkl/klinogrid/archive/nora3/zarr

# 1. Check queue state (Eqw = failed, hqw = held)
qstat -u \$USER | awk '\$3 ~ /^z/ {print \$5}' | sort | uniq -c

# 2. Inspect the failing log
tail -40 \$Z/logs/<def>/<name>_<step>.log

# 3. Fix the cause, delete held jobs for that chain, and rerun (finished stores are skipped)
qdel <held_job_ids>
scripts/submit_zarr_all.sh
```

* If a `load` part is missing during `final`, the script automatically attempts a repair via `load --parts 1/1`.

## Final Verification One-Liners

```bash
# Daily NetCDF check (expect: 0)
D=/lustre/storeB/project/metkl/klinogrid/archive/nora3/daily
grep -h "^CHECK" \$D/logs/*/nora3_daily_stats_*.log | grep -vc ": OK"

# Zarr check (expect: 21 OK)
Z=/lustre/storeB/project/metkl/klinogrid/archive/nora3/zarr
grep -h "^CHECK" $Z/logs/*/*_final.log \vert{} awk '{print$NF}' | sort | uniq -c
```
