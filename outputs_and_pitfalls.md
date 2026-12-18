# Outputs and Pitfalls

## Output Layout (`$OUT`)
```text
OUT/
├── sanity/          inventory_YYYY.csv (optional stage 0)
├── scan/YYYY/       acrr_scan_YYYYMM.nc, acrr_scan_hourly_YYYYMM.csv
├── static/          epochs.csv, epoch_NN_YYYYMM-YYYYMM.nc,
│                    monthly_summary.csv/.png, steps.csv/.png
├── daily/YYYY/MM/   acrr_24h_YYYYMMDDHH.nc       (final product 1, ~66 GB total)
├── norm/hist/       acrr_hist_YYYY.nc
├── norm/YYYY/MM/    acrr_24h_norm_YYYYMMDDHH.nc  (final product 2)
└── logs/<stage>/YYYY/  one log per task (last line: === <time> exit=0)
```

## Final Product Variables
* **Window statistics (`daily/`):** `n_valid`, `total`, `max_1h`, `n_wet_{0.2,0.5,1,2,5}`, `hour_of_max`, `time_centroid`, `conc_max`, `conc_top3`, `n_spells`, `longest_spell`, `total_nbh5`, `total_nbh25`, `wetfrac_nbh25`, `anaprop_hours`, `texture_mean`, `stationarity_mean`, `n_outage`, `n_sat_removed`, `n_speckle_removed`, `persistent_echo`, `qc_static`, `ratio_az`.
* **Normalised statistics (`norm/`):** `total_pct`, `total_z`, `max_1h_pct`, `max_1h_z`, `n_wet_1_pct`, `n_wet_1_z`, `p_wet_ref`, `n_ref`.
* **ML note:** Prefer `*_z` over raw `*_pct` (or pair `*_pct` with `p_wet_ref`), pass quality layers alongside, and fix test/validation years with `--exclude-years` before stage 5.

## PPI Pitfalls
* **New shell:** Always run `source ~/etc/profile_rhel8_python.sh` and `export PYTHONPATH=~/projects/radar_acrr-norway_postproc/src`.
* **Memory:** Keep SGE requests at `2G` per task (`daily` uses ~1.1 GB); never run heavy jobs on the login node.
* **Never write to `ROOT`.**
* **Stage order:** Never start stage 5 before stage 4 finishes (`-hold_jid acrr_nhist`), or it errors on incomplete histograms.
* **CSVs:** Written by Python with `\r\n` line endings.
* **Thresholds:** Constants at the top of `qc.py`, `static.py`, `steps.py`, `norm.py`.

## Known Open Points (Dec 2026 Run)
* Higher summer wet-hour intensity after 2017 (`0.65–0.85` vs `~0.55 mm/h`); format change is not a local-segment boundary.
* Coinciding mirror steps for Hægebostad and Bømlo in `2016-06`.
* 12-month plateaus in raw `max_1h` (single anomalous months; damped but not removed by normalisation).
* Spurious distant ring in the Rissa outage footprint (epoch 5).
* Short epochs (6 and 7, 2025–2026) lack outage footprints for most radars (need ≥168 h absent and ≥168 h present).

## Next Task (Not Started)
Build Zarr dataset via `anemoi-datasets`:
* Install `anemoi-datasets` on PPI.
* Decide variables (raw, normalised, quality layers; join `daily` and `norm`?), grid points (all vs covered only), NaN policy, date convention, chunking, location, update cadence.
* Choose test/validation years and rerun stage 5 with `--exclude-years` first.