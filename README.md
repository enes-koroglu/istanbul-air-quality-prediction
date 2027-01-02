# Istanbul Air Quality Prediction

## Project Overview

This project aims to classify air quality across Istanbul into five AQI categories: Good, Fair, Moderate, Poor, and Very Poor.

The study uses air quality measurements, meteorological variables, and engineered features to investigate the predictive performance of machine learning models. In addition to conventional model evaluation, the project focuses on **spatial generalization**, examining whether models trained on specific districts can accurately classify air quality in an unseen district, Kartal.

The project compares classical machine learning models and gradient boosting methods, evaluates the contribution of different feature groups through ablation experiments, and investigates the effect of meteorological variables and regional diversity on classification performance.

The main research objectives are:

- Evaluate the performance of Logistic Regression, Random Forest, HistGradientBoosting, and XGBoost.
- Investigate spatial generalization by training on different districts and testing on the unseen Kartal district.
- Examine the contribution of pollutant lag, rolling, trend, temporal, and meteorological features.
- Evaluate the effect of class balancing on model performance.
- Identify the limitations of regional transfer and classification of difficult AQI categories.

## Dataset

**Dataset:** Air Quality Monitoring Istanbul 2025-2026

**Source:** [Kaggle – Air Quality Monitoring Istanbul 2025-2026](https://www.kaggle.com/datasets/alirezasouri2/air-quality-monitoring-istanbul-2025-2026)

**Authors:** Souri, A. and Ebrahimishadman, M. (2026)

**License:** CC BY 4.0

The dataset contains:

- 18,264 observations
- 14 columns
- 10 districts in Istanbul
- Measurements covering March 2025 to April 2026

**Target variable:** AQI Label

The target variable represents five air quality categories:

- Good
- Fair
- Moderate
- Poor
- Very Poor

The dataset includes air quality measurements and meteorological information used for classification and feature engineering.

## Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Statsmodels
- GitHub
- Jupyter Notebook

## Repository Structure

- `data/`: Original dataset and source information
- `notebooks/`: End-to-end experimental notebook (`istanbul_aqi_end_to_end_pipeline.ipynb`) covering data loading, EDA, stale-sensor diagnostics, feature engineering, spatial generalization (Protocols A & B), ablation experiments (E5), regional transfer (E6), and error analysis
- `src/`: Reusable Python source code
- `reports/`: Reports, figures, experimental results, and analysis tables
- `requirements.txt`: Project dependencies
- `README.md`: Project description and reproducibility instructions

## How to Run

1. Open `notebooks/istanbul_aqi_end_to_end_pipeline.ipynb` in Google Colab (or click the **Open in Colab** badge at the top of the notebook).
2. Run the notebook cells in order.
3. Load the dataset directly from GitHub.
4. Inspect the dataset structure, missing values, and class distribution.
5. Perform data cleaning and exploratory data analysis.
6. Construct engineered features, including temporal, pollutant lag, rolling, trend, and meteorological features.
7. Apply the appropriate data splitting and preprocessing procedures.
8. Train and evaluate the selected machine learning models.
9. Run regional generalization and ablation experiments.
10. Compare the results using the selected evaluation metrics.

No manual CSV upload is required when the dataset is accessible through the configured GitHub source.

## Data Splitting and Experimental Design

The project evaluates spatial generalization using Kartal as an unseen test district.

The main experimental configurations include:

- **Nearby district:** Training on Kadıköy and evaluating on Kartal.
- **Distant district:** Training on Esenyurt and evaluating on Kartal.
- **Multi-region training:** Training on nine districts and evaluating on Kartal.

This experimental design investigates how geographic proximity and regional diversity affect model performance.

The project also uses validation data for model selection and experimentation. Data splitting and feature construction are designed to minimize temporal leakage, particularly when using lag and rolling features.

## Models

The following classification models are evaluated:

- Logistic Regression
- Random Forest
- HistGradientBoosting
- XGBoost

Logistic Regression is used as the classical baseline, while tree-based ensemble methods are evaluated for their ability to capture nonlinear relationships and interactions between features.

## Evaluation Metrics

Model performance is evaluated using:

- **Macro-F1:** Measures classification performance across classes while treating each class equally.
- **Balanced Accuracy:** Evaluates average recall across classes.
- **Quadratic Weighted Kappa (QWK):** Measures agreement between predicted and actual ordinal AQI categories while accounting for the severity of classification errors.
- **Class-specific Recall:** Examines the ability to identify individual AQI categories, particularly Poor and Very Poor.

## Main Results

The multi-region experiment trains models using nine districts and evaluates them on the unseen Kartal district.

| Model | Macro-F1 | Balanced Accuracy | QWK |
|---|---:|---:|---:|
| Logistic Regression | 0.6625 | 0.7655 | 0.7310 |
| Random Forest | 0.8624 | 0.8841 | 0.8980 |
| HistGradientBoosting | 0.9039 | 0.9131 | 0.9110 |
| XGBoost | 0.9070 | 0.9198 | 0.9101 |

XGBoost achieves the highest Macro-F1 and Balanced Accuracy in the multi-region experiment, while HistGradientBoosting achieves the highest QWK.

Regional comparison results indicate that models trained on geographically closer districts can perform better than models trained on distant districts. Multi-region training improves generalization compared with training on a single distant district.

## Ablation Experiments

Ablation experiments investigate the contribution of individual feature groups and class balancing.

The evaluated feature groups include:

- Pollutant Lag, Rolling, and Trend features
- Cyclical Time and Time_Diff features
- Meteorological interaction and Weather features
- Class balancing

The full XGBoost model achieves a Macro-F1 of 0.9070 in the multi-region experiment.

Removing pollutant Lag, Rolling, and Trend features reduces XGBoost Macro-F1 to 0.6234, indicating a substantial contribution from historical pollutant information and temporal trends.

Removing cyclical time and Time_Diff features reduces Macro-F1 to 0.9014.

Removing meteorological interaction and Weather features results in a Macro-F1 of 0.9108, suggesting that their contribution is limited under the evaluated configuration.

Removing class balancing increases HistGradientBoosting Macro-F1 to 0.9202, although class-specific performance and other metrics must also be considered.

## Reproducibility

- Random seeds: 42 (primary seed; multi-seed robustness experiments also evaluate seeds 42, 123, and 456)
- Python environment and dependencies are documented in `requirements.txt`.
- Dataset source and license are provided above.
- Experimental notebooks contain the data processing, feature construction, model training, and evaluation workflow.
- Results are obtained using a fixed unseen test district, Kartal, for regional generalization experiments.

## Limitations

The study has several limitations:

- Evaluation is based on a limited set of Istanbul districts and a specific unseen test district.
- Spatial generalization performance depends on the geographic and statistical characteristics of the training districts.
- Some AQI categories, particularly high-pollution categories, may be more difficult to classify accurately.
- The contribution of meteorological features may depend on the selected model and experimental configuration.
- Results from one unseen district may not represent generalization to all districts or other cities.
- Further validation is needed to assess robustness across different temporal and geographical settings.

## AI Usage Disclosure

Generative AI tools were used to assist with programming, code debugging, technical explanations, and documentation refinement during the development of this project.

The project team reviewed and validated the code, experimental results, and interpretations. The authors take responsibility for the final implementation, reported results, and conclusions.

## Project Status

**Completed experimental components:**

- Dataset loading and environment setup
- Exploratory data analysis and feature engineering
- AQI five-class classification
- Baseline and ensemble model comparison
- Regional generalization experiments using Kartal as an unseen test district
- Feature group ablation experiments
- Evaluation using Macro-F1, Balanced Accuracy, QWK, and class-specific metrics

**Remaining work:**

- Final academic paper writing and revision
- Literature comparison and discussion
- Final figures and tables
- Reproducibility and environment verification
- Final report formatting and submission preparation

This project investigates the predictive performance of machine learning models for Istanbul air quality classification, with particular emphasis on feature contribution and spatial generalization to unseen districts.


