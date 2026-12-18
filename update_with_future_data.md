# Update with Future Data

There is no automated update script yet. Below is the manual recipe using the current code (Appendix A.7) and the recommended two-stream design if regular updates are built later (Appendix B).

## Manual Update (Current Code)
First, extend the task ranges (`#$ -t 1-204` and `#$ -t 1-17`) in `jobs/*.sh` to cover the new months/years.

1. **Scan new months (stage 1):**
   ```bash
   qsub -t <new_month_tasks> jobs/scan_month.sh
   ```
2. **Rerun per-epoch products & calibration steps (stage 2):**
   ```bash
   qsub -hold_jid acrr_scan jobs/static.sh
   ```
   *Note:* This can change the last epoch, its quality maps, and detected calibration steps.
3. **Run window statistics (stage 3):**
   * For new months only: `qsub -t <new_month_tasks> jobs/daily_month.sh`
   * If stage 2 changed the last epoch, overwrite all months of that epoch:
     `EXTRA="--overwrite" qsub -t <epoch_month_tasks> -v EXTRA jobs/daily_month.sh`
4. **Rebuild current-year histogram (stage 4):**
   ```bash
   EXTRA="--overwrite" qsub -t <current_year_task> -v EXTRA jobs/norm_hist.sh
   ```
   *(If updating across a year boundary, also overwrite the previous year because the window day of `YYYY-01-01 06 UTC` belongs to `YYYY-12-31`.)*
5. **Recompute percentiles for the last 3 years (stage 5):**
   ```bash
   EXTRA="--overwrite" qsub -t <last_36_month_tasks> -v EXTRA jobs/norm_month.sh
   ```
   *Why 3 years:* The centred reference uses `y-3 .. y+3`, so new data changes the percentiles of the previous three years.

If a known network event happens (new radar, blanked sector, radar retired), add it to `FORCED_BOUNDARIES` in `src/acrr_norway/static.py` instead of waiting for automatic detection (3–4 month delay).

## Recommended Future Design: Two Streams (Appendix B)
Not yet implemented. Needed only if operational/NRT predictors are required; for ML training alone, a yearly reprocessing is enough.

* **Stream 1 — Daily NRT (`nrt/`):**
  * Runs daily (e.g. 10 UTC, self-resubmitting via `qsub -a`), catching up on all complete windows whose 24 h + 3 h buffer exist.
  * Reuses `daily --start --end` with the latest release's per-epoch products.
  * Uses a **past-only reference** (`y-6 .. y-1`) instead of `y-3 .. y+3` so percentiles stay consistent during the year (mark as provisional).
  * **New code needed:** `nrt` command, `norm --reference past`, `jobs/nrt_daily.sh`.
* **Stream 2 — Yearly reprocessing (`releases/vYYYY/`):**
  * Runs once a year (e.g. February) with the full chain into a versioned directory; reuses existing monthly scans.
  * Recomputes epochs, quality maps, footprints, calibration steps, histograms, and final percentiles (with the last 3 years marked `reference_complete=0`).
  * **New code needed:** `jobs/release.sh`, `jobs/monthly_update.sh`, `monitor` command, and metadata attributes (`product_version`, `processing_mode`, `reference_complete`).