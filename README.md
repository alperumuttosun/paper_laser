# Laser illumination reports, darkness and short-term clustering

R code, results and figures for an analysis of laser illumination reports filed with the U.S. Federal Aviation Administration (FAA), 2010–2024. The analysis uses daylight saving time (DST) transitions to estimate the effect of darkness on reports per flight operation, and a self-exciting (Hawkes) model to measure short-term clustering.

## Contents

| Item | Description |
|---|---|
| `step00_13_paper_laser.R` | Full analysis code (steps 00–13) |
| `paper_laser/` | Results (CSV files) |
| `paper_laser/figures/` | Figures (PNG and PDF, 1200 dpi; the code writes them to `paper_laser/`) |

## Code flow

| Step | What it does | Main outputs |
|---|---|---|
| 00 | Downloads the FAA laser incident files (2010–2025), reads and stacks all years | `step00_qc_by_year.csv` |
| 01 | Cleans dates, times and locations; merges reports into sessions | `step01_*.csv` |
| 02 | Adds coordinates, time zones and sun position; clock-shift test; Knox test | `step02_*.csv` |
| 03 | Knox test with fixed location and night totals; BTS flight operations; DST darkness model | `step03_*.csv` |
| 04 | Two-scale Hawkes model (EM algorithm) | `step04_*.csv` |
| 05 | Monte Carlo study and parametric bootstrap (999 replications) | `step05_*.csv` |
| 06 | Permanent DST scenario; short-term risk after a report | `step06_*.csv` |
| 07 | Figures and main tables | `fig*`, `table*.csv` |
| 08 | Placebo dates, rate-ratio decomposition, session threshold, clock shift 2021–2024 | `step08_*.csv` |
| 09 | Event study, difference-in-differences, displacement, Monte Carlo with unmodeled variation | `step09_*.csv` |
| 10 | Further DST designs, Hawkes checks, predictive check, correlated-variation Monte Carlo | `step10_*.csv` |
| 11 | Leave-one-out for airports without DST; risk by airport activity | `step11_*.csv` |
| 12 | Seasonal checks, 2021–2024 replication, sample flow, Hawkes sensitivity | `step12_*.csv` |
| 13 | Darkness model without the spring 2020 change | `step13_*.csv` |

## How to run

1. Set the environment variable `CRU130_DIR` to any folder; the code creates `paper_laser/` inside it and writes all outputs there.
2. Run the script from the top. Raw data are downloaded automatically into `paper_laser/raw_faa/`; files already present are not downloaded again.
3. Finished steps are skipped when their outputs exist. To rerun everything, start with an empty `paper_laser/` folder.
4. Steps 05, 09 and 10 run 999 Monte Carlo replications and take several hours; they resume from checkpoints.

R packages: data.table, readxl, openxlsx, curl, fixest, ggplot2, patchwork, scales, ragg (suncalc optional).

## Data sources

FAA laser incident reports; Bureau of Transportation Statistics (BTS) on-time performance data; OurAirports; OpenFlights. Raw files are not included in this repository; the code downloads them.

## License

Code: MIT. Results and figures: CC BY 4.0.
