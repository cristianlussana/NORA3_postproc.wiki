# WeatherGenerator & Open Items

## WeatherGenerator Integration

* **ECMWF branch:** `https://github.com/ecmwf/WeatherGenerator`
* **MET Norway working branch:** `https://github.com/metno/WeatherGenerator/tree/cristianl/metno-develop-20261118`
* **Generate stream config:**
  ```bash
  source ~/etc/profile_anemoi.sh
  python3 scripts/make_zarr.py wg 0606
  ```

## Recent Commit History (`NORA3_postproc`)

| Hash | Change |
| --- | --- |
| `d9ec16b` | report |
| `0d10ce4` | 0013 zarr |
| `69ae974` | 0014 copy |
| `bc202b4` | 0015 threads / exit 100 |
| `40e21c4` | 0016 caches |
| `5f40521` | 0017 chains |
| `8f7f567` | 0018 fig 1 |

## Open Items

* Hash of patch `0019` (no `/tmp`, `tests/conftest.py`) for the MET report (`sec:zarr`).
* First WeatherGenerator run on the last 10 years: `0606` stream, `2016-11-01` .. `2026-10-31`.
* Quality mask for boundary strips and glacier points.
* Train / validation / test split.
