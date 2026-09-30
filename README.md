# CMIP_7-Analysis
CMIP Phase 7 (CMIP7) is the ongoing seventh phase of the Coupled Model Intercomparison Project, designed to coordinate climate models and provide updated projections for the upcoming Intergovernmental Panel on Climate Change (IPCC) AR7 assessment.

# CMIP7 Climate Analysis — CanESM5-1 & Multi-Model Extreme Indices

Analysis toolkit for CMIP7-generation daily climate data, covering both a
single-model deep dive (CanESM5-1, `esm-hist`) and a 21-model, bias-corrected
ensemble analysis of extreme precipitation over Pakistan (Sindh domain, SSP2-4.5).

The repository provides ready-to-run Jupyter notebooks and shell/CDO pipelines
for loading, cleaning, and analyzing daily precipitation and temperature data,
computing ETCCDI-style climate extreme indices, and producing publication-quality
figures — without needing to write the boilerplate xarray/CDO code from scratch.

---

## ✨ What's inside

| Component | Description |
|---|---|
| **CanESM5-1 single-model notebooks** | Global-mean trends, climatology, seasonal cycles, warming maps, and ETCCDI extreme indices for `pr`, `tas`, `tasmax`, and `tasmin` (1850–2021, `esm-hist`, member `r3i1p2f1`) |
| **Multi-model Rx5day (JJAS) pipeline** | CDO shell script + Python notebook to compute the ETCCDI-style Rx5day index, restricted to the monsoon season (June–September), across 21 bias-corrected GCMs |
| **Distribution-shift diagnostics** | Four-panel comparison figures (PDF, exceedance curve / Q–Q plot, percentile-change with bootstrap confidence intervals, summary table) for detecting how a variable's distribution has changed between two periods |
| **NetCDF → CSV conversion utilities** | Batch conversion of per-model index outputs into tidy, two-column (`year`, value) CSVs for downstream use in Excel, R, or plotting tools |

---

## 📁 Repository structure

```
.
├── notebooks/
│   ├── pr_analysis_CanESM5-1.ipynb          # Precipitation: trends, climatology, extremes
│   ├── tas_analysis_CanESM5-1.ipynb         # Daily-mean temperature
│   ├── tasmax_analysis_CanESM5-1.ipynb      # Daily-max temperature (TXx, TX90p, WSDI, ...)
│   ├── tasmin_analysis_CanESM5-1.ipynb      # Daily-min temperature (TNn, TN10p, CSDI, ...)
│   ├── rx5day_jjas_etccdi_multimodel.ipynb  # 21-model Rx5day (JJAS), grid-point NetCDF output
│   └── plot_rx5day_jjas.ipynb               # Plotting: time series, ranking, box plot, spatial maps
├── scripts/
│   └── rx5day_jjas.sh                       # CDO one-liner: Rx5day restricted to JJAS
├── data/
│   ├── raw/                                 # Original CMIP7 / ISIMIP3BASD-style input files (not tracked)
│   └── final/ssp245/pr/                     # Bias-corrected daily pr, 21 models, ssp245
├── rx5day_jjas_output/
│   ├── netcdf/                              # Per-model + combined Rx5day NetCDF outputs
│   ├── csv/                                 # Per-model year/value CSV exports
│   └── plots/                               # Generated figures
└── README.md
```

> **Note:** adjust this tree to match your actual folder layout if it differs —
> this reflects the structure produced by the notebooks/scripts in this repo.

---

## 📊 Data

- **Model:** CanESM5-1 (single-model notebooks) and a 21-member multi-model
  ensemble (Rx5day pipeline), listed in `data/final/ssp245/pr/`
- **Experiments:** `esm-hist` (historical) for the CanESM5-1 notebooks;
  `ssp245` (bias-corrected) for the multi-model ensemble
- **Variables:** `pr` (precipitation), `tas` (mean temperature), `tasmax`,
  `tasmin` — all daily resolution
- **Domain:** global (CanESM5-1 files) and a regional 22 km bias-corrected
  domain over Sindh, Pakistan (multi-model files)
- **Period:** 1850–2021 (CanESM5-1); 1979–2030 (bias-corrected ensemble)

Raw and processed data files are **not tracked in this repository** — the
notebooks expect them to be available locally or mounted from your data
storage. Update the `FILE` / `PR_DIR` variables in each notebook's
configuration cell to point at your own data paths.

---

## 🔧 Requirements

```bash
pip install xarray netCDF4 dask cftime numpy scipy pandas matplotlib --break-system-packages
# optional, for map projections and coastlines:
pip install cartopy --break-system-packages
```

The Rx5day shell pipeline additionally requires **[CDO](https://code.mpimet.mpg.de/projects/cdo)**
(Climate Data Operators) to be installed and on your `PATH`.

---

## 🚀 Getting started

### 1. Single-model analysis (CanESM5-1)

Open any of the `notebooks/*_analysis_CanESM5-1.ipynb` files, set the `FILE`
path in the configuration cell to your local `.nc` file, and run top to
bottom:

```python
FILE = "pr_tavg-u-hxy-u_day_glb_g120_CanESM5-1_esm-hist_r3i1p2f1_18500101-20211231.nc"
```

Each notebook produces global-mean time series, climatology maps, seasonal
cycles, trend maps, and the relevant ETCCDI extreme indices for that variable.

### 2. Multi-model Rx5day (JJAS)

**Option A — CDO (fast, one model at a time):**

```bash
chmod +x scripts/rx5day_jjas.sh
./scripts/rx5day_jjas.sh data/final/ssp245/pr/pr_..._MRI-ESM2-0.nc \
                         rx5day_jjas_output/rx5day_jjas_MRI-ESM2-0.nc
```

Loop over all models at once:

```bash
mkdir -p rx5day_jjas_output
for f in data/final/ssp245/pr/pr_sindh_sim-hist-fut_22km_BC_*.nc; do
    model=$(basename "$f" .nc | sed 's/.*_BC_//')
    ./scripts/rx5day_jjas.sh "$f" "rx5day_jjas_output/rx5day_jjas_${model}.nc"
done
```

**Option B — Python/xarray (grid-point output, full ETCCDI metadata):**

Open `notebooks/rx5day_jjas_etccdi_multimodel.ipynb`, set `PR_DIR`, and run.
This produces one NetCDF per model plus a combined multi-model file.

### 3. Visualize the results

Open `notebooks/plot_rx5day_jjas.ipynb`, point `INDIR` at your Rx5day output
folder, and run — this generates the time series, model ranking, box plot,
and spatial map figures.

---

## 📐 Index definitions

| Index | Definition |
|---|---|
| **Rx5day** | Maximum precipitation total over any consecutive 5-day period |
| **Rx1day** | Maximum 1-day precipitation total |
| **R95p** | Total precipitation on days exceeding the baseline 95th percentile |
| **CDD / CSDI** | Longest run of consecutive dry days / cold days below a threshold |
| **WSDI** | Warm Spell Duration Index — days in spells of ≥6 consecutive days above the baseline 90th percentile |
| **TXx / TNn** | Annual hottest day / coldest night |
| **TX90p / TN10p** | Percentage of days above/below the calendar-day 90th/10th percentile baseline |

All percentile-based indices use a configurable baseline period (default
`1850–1900` for CanESM5-1, adjustable in each notebook's configuration cell).
The JJAS-restricted Rx5day used in the multi-model pipeline is a common
adaptation for monsoon-driven regions and is **not** the literal annual
ETCCDI index — see the notebook markdown cells for the exact definition used.

---

## 🤝 Contributing

Issues and pull requests are welcome. If you add a new index or notebook,
please follow the existing structure: a configuration cell at the top, clear
section headers, and helper functions with docstrings.

## 📄 License

[Add your license here — e.g. MIT, Apache 2.0]

## 🙏 Acknowledgments

- CMIP7 / CanESM5-1 data provided by [Environment and Climate Change Canada / CCCma]
- Bias-corrected regional data processed following the ISIMIP3BASD methodology
- Extreme indices follow the [ETCCDI](http://etccdi.pacificclimate.org/) definitions
