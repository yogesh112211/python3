# Customer Intelligence and Retention Platform

BCA Semester 6 major project prototype for customer analytics and churn-risk exploration.

## Overview

This project uses a customer dataset to explore churn patterns, train and evaluate classification models, provide a simple prediction interface, and record prediction history in SQLite.

## Features

- Customer KPI dashboard and exploratory charts
- Segment and regional churn analysis
- Filterable customer explorer
- Churn prediction using a scikit-learn pipeline
- Rule-based retention suggestions
- SQLite prediction history
- Automated tests and Docker configuration

## Dataset

Place the university-provided customer workbook at `data/raw/Client_Data_Set.xlsx`. The workbook is not distributed in this repository. The loader filters data rows by the customer ID format and validates the expected fields.

The source workbook contains 2,200 customer records across 15 fields: 643 marked churned and 1,557 retained (29.23% churn). These are descriptive dataset statistics, not business-wide estimates.

## Setup (Windows PowerShell)

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m src.train
.\.venv\Scripts\python.exe -m pytest -v
.\.venv\Scripts\python.exe -m streamlit run app/main.py
```

Then open `http://localhost:8501`.

## Docker

```bash
docker compose up --build
```

Then open `http://localhost:8501`.

## Model evaluation and limitations

The checked-in evaluation report records the current training run and its held-out metrics. The model showed weak discrimination (ROC-AUC 0.5579; F1 0.4073) on that split. It is an academic demonstration, not a production-ready churn system. Raw probabilities have not been calibrated and risk bands are presentation heuristics. Do not use predictions as guaranteed outcomes.

For a fresh run, train the model locally using the commands above and inspect `artifacts/metrics.json`.

## Project structure

```text
app/          Streamlit application
src/          Data loading, analytics, training, prediction and database modules
tests/        Automated tests
docs/         Architecture, analysis, requirements and test documentation
artifacts/    Evaluation outputs and model files
data/raw/     Local input data (not committed)
```

## Academic use

Use this repository with the university's project workbook. Verify all results on your own machine, take screenshots of the running application, and complete the workbook from the work actually performed. Follow your institution's rules for acknowledging tools and external assistance.

## License

For academic use. Add a licence only if redistribution terms are intended.