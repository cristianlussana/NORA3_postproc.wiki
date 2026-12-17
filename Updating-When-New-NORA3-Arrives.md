# Updating When New NORA3 Files Arrive

New NORA3 months flow through the same three stages. Only the **last decade store (`2021–2030`)** needs to be rebuilt.

The normalization statistics period is fixed to **1961–2025** (`to 2025-12-31`), so writing common statistics back into the rebuilt stores keeps normalization identical across all decades.

## Commands

```bash
# 1. Stage 1 & 2: process new months (module Python 3.10)
source ~/etc/profile_rhel8_python.sh
qsub -t 791-792 scripts/submit_6h.sh        # adjust -t for later months
qsub -t 791-792 scripts/submit_daily.sh     # adjust -t for later months

# 2. Update ZARR_LAST_DAY in config.py to the new last day

# 3. Stage 3: rebuild only the 2021 decade store for all 3 definitions (anemoi venv)
source ~/etc/profile_anemoi.sh
for d in 0606 1818 0000; do
    scripts/submit_zarr.sh \$d 2021
done

# 4. Re-apply common 1961-2025 statistics and verify
python3 scripts/make_zarr.py stats
python3 scripts/make_zarr.py list
```

## Quick Checks After Update

```bash
Z=/lustre/storeB/project/metkl/klinogrid/archive/nora3/zarr
grep -h "^CHECK" $Z/logs/*/*_final.log \vert{} awk '{print$NF}' | sort | uniq -c   # expect: 21 OK
```
