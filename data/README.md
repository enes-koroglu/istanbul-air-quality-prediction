# Istanbul Air Quality Dataset (`istanbul_aqi_data_combined.csv`)

## Source & Citation
- **Dataset:** Air Quality Monitoring Istanbul 2025–2026
- **Kaggle Link:** https://www.kaggle.com/datasets/alirezasouri2/air-quality-monitoring-istanbul-2025-2026
- **Authors:** Souri, A. and Ebrahimishadman, M. (2026), Kaggle Datasets
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - Attribution and an indication of preprocessing/modifications are required when reusing this dataset.

## Dataset Summary
- **Shape:** 18,264 rows × 14 columns
- **Date Range:** `2025-03-29 12:24:23` to `2026-04-02 12:31:04`
- **Districts (10):** `Aksaray`, `Alibeykoy`, `Basaksehir`, `Besiktas`, `Esenyurt`, `Kadikoy`, `Kartal`, `Sariyer`, `Umraniye`, `Uskudar`
- **Columns:** `Province`, `Timestamp`, `Weather`, `Temp`, `Pressure`, `Humidity`, `Wind`, `PM2.5`, `PM10`, `O3`, `NO2`, `SO2`, `CO`, `AQI Label`

## Preprocessing & Data Quality Notes (Verified in EDA)
1. **Standard & Scale Transition (`2025-06-24`):** Records prior to `2025-06-24` mix US-EPA 6-class labels and WAQI sub-index scales (`CO` median 5.4–19.1) with post-`2025-06-24` OpenWeatherMap/CAQI 5-class labels (`Good`, `Fair`, `Moderate`, `Poor`, `Very Poor`) and µg/m³ pollutant concentrations (`14,140` raw rows post-transition). Modeling pipelines align or restrict to `Timestamp >= 2025-06-24` and reconstruct the unified 5-class `AQI_Target` deterministically from the 5 threshold pollutants (`PM2.5`, `PM10`, `O3`, `NO2`, `SO2`).
2. **Missing & Sentinel Values:** Raw CSV contains 3 explicit `NaN` cells (`Weather`: 1, `SO2`: 2) plus hidden `-9.999e+12` sensor sentinel errors (`PM10`: 40 rows, `PM2.5`: 10 rows). All negative pollutant values are treated as `NaN`.
3. **Frozen Sensor (`Stale API`) Repeats:** `3,419` rows in the full dataset (`3,370` pre-`2025-06-24`, `39` post-`2025-06-24`) repeat identical numeric measurements across advancing timestamps.
4. **Target Leakage Guard:** `AQI_Target` is deterministically computed from contemporaneous pollutant levels; modeling inputs `X` strictly exclude contemporaneous pollutants and use causal station-wise lagged measurements (`lag1`+) and meteorological features.
