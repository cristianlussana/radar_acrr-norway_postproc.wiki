# Reproduce the Archive

Exact steps to reproduce the December 2026 run (commit `a8baa87`) on MET Norway's PPI. All steps are restartable: existing output files are skipped unless `--overwrite` is passed.

## 1. Environment & Clone
```bash
ssh ppi-r8login-b2.int.met.no
mkdir -p ~/projects && cd ~/projects
git clone https://github.com/cristianlussana/radar_acrr-norway_postproc.git
cd radar_acrr-norway_postproc
git checkout a8baa87

source ~/etc/profile_rhel8_python.sh
export PYTHONPATH=$PWD/src
export REPO=$HOME/projects/radar_acrr-norway_postproc
export ROOT=/lustre/storeB/project/remotesensing/radar/acrr-norway
export OUT=/lustre/storeB/project/metkl/klinogrid/archive/radar_acrr-norway_postproc

python3 tools/sanity_check.py env
python3 -m pip install --user pytest   # once; pytest is not in the PPI module
PYTHONPATH=src:tests python3 -m pytest -q tests
```

## 2. Quick Smoke Tests (Optional)
Check the reader on one window:
```bash
python3 -m acrr_norway hours --start 2026-12-03T06 --end 2026-12-04T06
```

Optional full archive inventory (stage 0, 17 years):
```bash
qsub jobs/sanity_inventory.sh
# once finished:
python3 tools/sanity_check.py summary --out $OUT/sanity
```

Test stage 1 & stage 3 on one month (`2022-01` = task `145`):
```bash
qsub -t 145 jobs/scan_month.sh
python3 -m acrr_norway daily --start 2022-01-14T06 --end 2022-01-15T06 --no-static
# inspect, then remove the temporary file before the full run:
rm $OUT/daily/2022/01/acrr_24h_2022011506.nc
```

## 3. Full Chain Submission (Stages 1–5)
Task indices: month = `(YYYY - 2010) * 12 + MM` (`1` = `2010-01`, `204` = `2026-12`); year = `YYYY - 2009` (`1` = `2010`, `17` = `2026`).

| Stage | Job script (name) | Tasks | Cost/task | Output |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `scan_month.sh` (`acrr_scan`) | 204 months | ~1 min | `scan/YYYY/` |
| 2 | `static.sh` (`acrr_static`) | 1 job | 15–20 min | `static/` |
| 3 | `daily_month.sh` (`acrr_daily`) | 204 months | ~10 min | `daily/YYYY/MM/` |
| 4 | `norm_hist.sh` (`acrr_nhist`) | 17 years | a few min | `norm/hist/` |
| 5 | `norm_month.sh` (`acrr_norm`) | 204 months | a few min | `norm/YYYY/MM/` |

Submit all stages at once with `-hold_jid`:
```bash
cd ~/projects/radar_acrr-norway_postproc
qsub jobs/scan_month.sh
qsub -hold_jid acrr_scan jobs/static.sh
qsub -hold_jid acrr_static jobs/daily_month.sh
qsub -hold_jid acrr_daily jobs/norm_hist.sh
qsub -hold_jid acrr_nhist jobs/norm_month.sh
qstat -u $USER
```

To exclude ML test/validation years from all reference histograms (e.g. `2020,2023`), replace the last line with:
```bash
EXCLUDE=2020,2023 qsub -hold_jid acrr_nhist -v EXCLUDE jobs/norm_month.sh
```

To override defaults, export `REPO`, `ROOT`, `OUT` and pass `qsub -v REPO,ROOT,OUT`.

## 4. Verify Logs & Outputs
```bash
for f in $OUT/logs/*/*/*.log $OUT/logs/static/*.log; do
  tail -n 1 "$f" | grep -q "exit=0" || echo "FAILED: $f"
done

ls $OUT/scan/*/acrr_scan_??????.nc | wc -l      # 204
cat $OUT/static/epochs.csv                       # 8 epochs
ls $OUT/static/epoch_*.nc | wc -l                # 8
cat $OUT/static/steps.csv                        # kept=1: 10 steps on 7 radars
ls $OUT/daily/*/*/acrr_24h_*.nc | wc -l          # ~6100
ls $OUT/norm/hist/acrr_hist_*.nc | wc -l         # 17
ls $OUT/norm/*/*/acrr_24h_norm_*.nc | wc -l      # matches daily
```

Rerun a single failed task:
```bash
qsub -t <task> jobs/<script>.sh
```

Force-overwrite an entire stage:
```bash
EXTRA="--overwrite" qsub -v EXTRA jobs/<script>.sh
```

## 5. Single Interactive Commands
```bash
export PYTHONPATH=$REPO/src
python3 -m acrr_norway scan --month 2022-01
python3 -m acrr_norway static
python3 -m acrr_norway steps
python3 -m acrr_norway daily-month 2022-01
python3 -m acrr_norway daily --start 2022-01-14T06 --end 2022-01-15T06
python3 -m acrr_norway norm-hist --year 2022
python3 -m acrr_norway norm-month 2022-01 [--exclude-years 2020,2023]
```
Common flags: `--out DIR`, `--root DIR` (before subcommand), `--overwrite`. For `daily`: `--end-hour` (default `6`), `--hours` (default `24`), `--static DIR`, `--no-static`.

## 6. Diagnostics & Report Figures
```bash
# Hourly animation with anaprop indices
python3 tools/animate_hours.py --start 2018-06-30T06 --end 2018-07-01T06 \
  --lat 59.5 --lon 4.0 --size 250 --out ~/anaprop_20180701.gif

# Drift plot: raw vs normalised statistics
python3 tools/drift_check.py --png ~/acrr_drift_check.png

# Quick report figures
python3 tools/report_figures.py qmaps --epoch 5 --radar noand --png ~/fig_qmaps.png
python3 tools/report_figures.py window --end 2023-08-08T06 --png ~/fig_window.png
python3 tools/report_figures.py compare --end 2023-02-05T06 --lat 58.65 --lon 6.88 --size 120 --png ~/fig_windfarm.png
python3 tools/report_figures.py anaprop --case 2018-06-30 59.5 4.0 --case 2017-02-14 58.3 9.5 --case 2023-08-07 61.0 10.0

# Heavy report figures (run via SGE, writes to $OUT/figures/)
CMD="qcstats --step 3" qsub -v CMD jobs/report_figures.sh
CMD="clim" qsub -v CMD jobs/report_figures.sh
```