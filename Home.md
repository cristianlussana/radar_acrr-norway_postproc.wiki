# radar_acrr-norway_postproc

Radar-only post-processing chain turning the MET Norway hourly radar composite (`acrr-1h`, 1 km UTM33, `1554 x 1869`, 2010–2026) into quality-controlled 24 h (06–06 UTC) CF-1.8 netCDF precipitation predictors for ML models (`anemoi-datasets`).

## Pipeline (3 levels)
1. **Archive level (`scan/` → `static/`):** Monthly per-pixel counters → 8 network epochs (`201001`, `201010`, `201208`, `201409`, `201609`, `201708` format change, `202508` Rássegálvárri, `202607` Stad sector blanked) → per-epoch geometry, quality maps/flags, outage footprints, and single-radar calibration steps.
2. **Window level (`daily/`):** Hourly QC (frame saturation, frame jump, anaprop texture/stationarity, epoch mask, outages, isolated saturation, speckle, persistent echoes) → 24 h window statistics & quality layers (**final product 1**).
3. **Normalisation (`norm/`):** Percentiles (`_pct`) and standard normal scores (`_z`) of `total`, `max_1h`, and `n_wet_1` against local references (same 5 km block, ±4 dekads, ±3 years, same local segment) (**final product 2**).

Time convention: file/time coordinate = window end (`t1`, e.g. `06 UTC`); window day for normalisation = window start (`t0`).

## Quick Reference (December 2026 Run)
| Item | Value |
| :--- | :--- |
| Report commit | `a8baa87` (patch `0016`: footprints only for active radars) |
| Patches applied | `0001`–`0018` (next patch: `0019`) |
| Login node | `ppi-r8login-b2.int.met.no` (RHEL8) |
| `REPO` | `$HOME/projects/radar_acrr-norway_postproc` |
| `ROOT` (input, read-only) | `/lustre/storeB/project/remotesensing/radar/acrr-norway` |
| `OUT` (output) | `/lustre/storeB/project/metkl/klinogrid/archive/radar_acrr-norway_postproc` |
| Batch system | SGE (`qsub`), project `NVE-Flom`, queue `research-r8.q`, 2 GB/task, max 25 concurrent |
| Archive covered | 2010-01-01 to 2026-12-04 (6096 daily input files; ~6115 windows; ~66 GB for `daily/`) |

## Pages
* [[Reproduce the Archive|Reproduce-the-Archive]] — exact step-by-step recipe to recreate the run on disk.
* [[Update with Future Data|Update-with-Future-Data]] — manual incremental update + future NRT/yearly design.
* [[Outputs and Pitfalls|Outputs-and-Pitfalls]] — directory layout, verification counts, PPI gotchas, open points, and next task (`anemoi-datasets`).