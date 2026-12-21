# End-to-End Electricity Consumption Forecasting Pipeline on Microsoft Azure

Hourly electricity-consumption forecasting built in two phases: a local Python baseline (Pandas + scikit-learn) and a cloud deployment on Microsoft Azure — schema-validated ingestion with **Azure Data Factory** into a date-partitioned **ADLS Gen2** data lake, then training and real-time inference in **Azure Machine Learning** (Designer).

The full architecture, screenshots and step-by-step build are documented in the committed technical report: [`Azure_Electricity_Consumption_Forecasting_Report.pdf`](Azure_Electricity_Consumption_Forecasting_Report.pdf) (10 pages). The Azure resources themselves were provisioned in the Azure Portal / ML Studio; this repository contains the data, the local modelling notebooks, and that report — there is no Infrastructure-as-Code in the repo.

## Dataset

- Hourly regional electricity load (`Datetime`, `PJME_MW` in megawatts), **145,366 records** spanning 2002-01-01 to 2018-08-03, committed at `data/raw/dataset-electric-6b0361bc9dd9f506891054.csv`.
- Aggregated grid-level data only — no personal data (see the GDPR notes in the report).

## Phase 1 — Local exploration & baseline (notebooks)

| Notebook | What it does |
| --- | --- |
| `notebooks/EDA.ipynb` | Data profile, duplicate/missing checks, consumption patterns by hour, day of week and month |
| `notebooks/preprocessing.ipynb` | Cleaning + feature engineering + chronological split, writes `data/processed/X_train.csv` etc. |
| `notebooks/training.ipynb` | Linear Regression vs. naive lag-24 persistence baseline, metrics, actual-vs-predicted and residual plots |

Cleaning and features (notebook code): timestamps parsed and sorted; 4 duplicate timestamps from autumn clock changes deduplicated (first kept); the series is reindexed to a strict hourly frequency and the 30 resulting gaps forward-filled; extreme values beyond ±3σ are kept deliberately as real weather-driven peaks. Features are calendar fields (`Hour`, `DayOfWeek`, `Month`, `Year`, `IsWeekend`) plus autoregressive terms — `lag24` (same hour yesterday), `lag168` (same hour last week) and `roll_24` (trailing 24 h mean, shifted to avoid leakage).

The split is **chronological, 80/20 without shuffling** (116,179 train rows ending 2015-04-10 19:00; 29,045 test rows from 2015-04-10 20:00).

### Local results

From the executed output in `notebooks/training.ipynb`:

| Metric | Linear Regression | Baseline (lag24 persistence) |
| --- | ---: | ---: |
| MAE (MW) | 1,837.4 | 2,184.3 |
| RMSE (MW) | 2,448.8 | 3,009.0 |
| R² | 0.858 | 0.785 |
| MAPE | 5.82 % | 6.93 % |

Residual analysis in the notebook/report shows the linear model under-predicts extreme heatwave/cold-snap peaks, since it has no weather inputs.

## Phase 2 — Azure cloud pipeline (documented in the PDF report)

As described and evidenced with screenshots in the report (sprint of 23–27 Nov 2026, ML workspace in North Europe):

1. **Storage (ADLS Gen2):** storage account with hierarchical namespace enabled and two private containers, `source` (landing) and `datalake`.
2. **Ingestion (Azure Data Factory):** pipeline `pl_ingest_raw` runs a Get Metadata validation (file exists, 2 columns, expected schema `Datetime`/`PJME_MW`) before a Copy activity that lands the unmodified file under a date-partitioned path `raw/YYYY/MM/DD/`. The report records a successful run ingesting all 145,366 rows.
3. **Machine learning (Azure ML):** workspace `mlw-elec-forecasting` with a datastore/data asset pointing at the partitioned lake file and an autoscaling CPU compute cluster (`Standard_DS11_v2`, 0–1 nodes). A Designer training pipeline (`forecasting-train-pipeline`) cleans missing/duplicate rows, casts `Datetime`, extracts calendar features with a custom Python module, splits chronologically 80/20, and trains/evaluates a Linear Regression.
4. **Model registry & inference:** the trained model was registered (`forecastingmodelv1`) and a real-time inference pipeline (`forecasting-realtime-inference`) was generated from it, with the target column removed from the scoring schema, and verified end-to-end in Designer.

Honest limitation, noted in the report itself: the Designer graph uses calendar features only (no `lag24`/`lag168`/`roll_24`), so its accuracy is lower than the local Phase 1 model. The report's roadmap covers adding weather covariates, gradient-boosted trees, Managed Identity instead of account keys, and scheduled retraining on new daily partitions.

## Tech stack

- **Local:** Python 3.14 (`.python-version`), uv, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn
- **Cloud (per report):** Azure Data Lake Storage Gen2, Azure Data Factory, Azure Machine Learning (Designer, model registry, real-time inference), autoscaling compute cluster

## Project structure

```
end-to-end-Azure-pipeline/
├── data/
│   ├── raw/                    # hourly load CSV (145,366 rows)
│   └── processed/              # X_train / X_test / y_train / y_test from preprocessing.ipynb
├── notebooks/
│   ├── EDA.ipynb
│   ├── preprocessing.ipynb
│   └── training.ipynb
├── Azure_Electricity_Consumption_Forecasting_Report.pdf
├── pyproject.toml
└── main.py                     # IDE template stub, not an entry point
```

## Getting started (local baseline)

Prerequisites: Python 3.14 and [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
git clone https://github.com/Abd0id/end-to-end-Azure-pipeline.git
cd end-to-end-Azure-pipeline
uv sync
uv run jupyter lab notebooks/
```

Run `EDA.ipynb` → `preprocessing.ipynb` → `training.ipynb` in order (paths are relative to `notebooks/`). The processed CSVs are already committed, so `training.ipynb` can also be run directly.

Reproducing Phase 2 requires your own Azure subscription and following the step-by-step build in the PDF report; no Azure credentials, connection strings or deployment scripts are stored in this repository, and no environment variables are needed for the local notebooks. There is no automated test suite.

## Author

Abdellah Idfath ([@Abd0id](https://github.com/Abd0id))
