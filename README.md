# Istanbul Air Quality Prediction

## Project Overview

This project performs **5-class Air Quality Index (`AQI_Target`: `Good`, `Fair`, `Moderate`, `Poor`, `Very Poor`) classification** across Istanbul districts using meteorological variables, cyclical time features, and strictly causal lagged pollutant measurements. It evaluates cross-regional generalization by holding out an unseen test district (**Kartal**) under both Spatial Hold-Out and Strict Spatio-Temporal Hold-Out protocols.

*(Note: Early Stage 1 scoping considered next-day `PM2.5` regression, which was explicitly excluded in favor of leak-free 5-class `AQI_Target` classification.)*

## Dataset

- **Dataset:** Air Quality Monitoring Istanbul 2025–2026 (`data/istanbul_aqi_data_combined.csv`)
- **Source:** https://www.kaggle.com/datasets/alirezasouri2/air-quality-monitoring-istanbul-2025-2026
- **Authors:** Souri, A. and Ebrahimishadman, M. (2026)
- **License:** CC BY 4.0 (see [data/README.md](data/README.md) for attribution and preprocessing details)
- **Size:** 18,264 observations × 14 columns across 10 Istanbul districts (`2025-03-29` to `2026-04-02`; `14,100` valid observations in the single-standard `>= 2025-06-24` period)

## Technologies

- Python (`3.13.18`)
- Google Colab & Jupyter Notebooks
- Pandas (`2.2.3`), NumPy (`2.4.6`), Scikit-learn (`1.6.1`), XGBoost, Statsmodels
- Matplotlib (`3.10.0`), Seaborn

## Repository Structure

- `data/`: Dataset CSV (`istanbul_aqi_data_combined.csv`) and dataset/license documentation (`data/README.md`)
- `notebooks/`:
  - `notebooks/01_data_loading.ipynb`: Initial data loading, schema validation, and preliminary chronological split
  - `notebooks/02_asama6_baseline.ipynb`: EDA, preprocessing decisions, and Stage 6 baseline comparisons
  - `notebooks/03_kartal_unified_experiments.ipynb`: Unified Kartal hold-out pipeline (Cells 0–57) including frozen-sensor deduplication check, Strict Spatio-Temporal evaluation (`>= 2025-12-15`), `XGBoost` vs `HistGradientBoosting` 3-seed comparison, ablation (`E5`), regional comparison (`E6`), and Stage 9 error analysis
- `src/`: Reusable Python source code
- `reports/`: Reports, figures, and CSV evaluation tables
- `requirements.txt`: Valid `pip` project dependencies

## How to Run

1. Open `notebooks/03_kartal_unified_experiments.ipynb` in Google Colab (or run locally after `pip install -r requirements.txt`).
2. Run the notebook cells in order; the dataset is loaded directly from GitHub (`data/istanbul_aqi_data_combined.csv`).
3. Outputs from Cells 53–57 generate unified benchmark, ablation, regional comparison CSVs, and normalized confusion matrix figures.

## Evaluation Protocols & Reproducibility

- **Primary Metric:** `Macro-F1` (supported by `Balanced Accuracy`, `Quadratic Weighted Kappa (QWK)`, and `Poor` / `Very Poor` recall with class support).
- **Spatial Hold-Out (Stage 6.1):** `Kartal` held out completely as test; remaining 9 stations split chronologically 85% Train / 15% Validation on `Timestamp >= 2025-06-24`.
- **Strict Spatio-Temporal Hold-Out:** Zero calendar and station overlap (`Train < 2025-12-01` on 9 stations, `Validation [2025-12-01, 2025-12-15)` on 9 stations, `Kartal Test >= 2025-12-15`).
- **Random Seeds:** `42`, `123`, `456`.
