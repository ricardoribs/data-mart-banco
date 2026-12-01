# Bank Data Mart Pipeline

An end-to-end data engineering demonstration for a modern banking data mart. The project moves operational banking records from PostgreSQL into Google BigQuery, orchestrates ingestion and transformation with Apache Airflow, models analytical datasets with dbt, and provides a Ruby command-line consumer for the resulting customer KPIs.

The repository uses sample data and is intended for learning and demonstration. It is not a production credit decisioning or banking system.

## Executive Summary

| Area | Implementation |
| --- | --- |
| Source | PostgreSQL tables for users, loans, investments, and card transactions |
| Ingestion | Python and pandas, configured with YAML |
| Warehouse | BigQuery raw, staging, metadata, and mart datasets |
| Orchestration | Airflow DAG for ingestion, dbt runs, and dbt tests |
| Analytics | dbt staging views and customer-level mart models |
| Consumption | Ruby CLI that queries the KPI mart and masks names by default |
| Local infrastructure | Docker Compose |

## Architecture Overview

```mermaid
flowchart LR
    PG[(PostgreSQL source)]
    AF[Apache Airflow DAG]
    ING[Python ingestion]
    RAW[(BigQuery: bank_raw)]
    STAGE[(BigQuery: bank_raw_staging)]
    META[(BigQuery: bank_meta)]
    DBT[dbt staging views]
    MART[(BigQuery: bank_mart)]
    CLI[Ruby analytics CLI]

    PG --> ING
    ING --> STAGE
    STAGE --> RAW
    ING --> META
    RAW --> DBT
    DBT --> MART
    MART --> CLI

    AF -. orchestrates .-> ING
    AF -. runs dbt .-> DBT
    AF -. validates models .-> MART
```

Airflow runs the configured sequence: Python ingestion, `dbt run`, and `dbt test`. The DAG is scheduled daily at 05:00 with catch-up disabled. The Ruby application is a command-line example; it is not an HTTP API.

## Data Flow and Models

1. **Extract and load:** Python reads the source tables from PostgreSQL, validates configured columns, converts configured date fields, and loads records into BigQuery. Table and schema settings are maintained in `config/tables.yaml` and `config/schemas.yaml`.
2. **Warehouse layers:** Ingestion uses `bank_raw_staging` as a load area and writes source tables to `bank_raw`. Ingestion logs and data quality metrics are written to `bank_meta`.
3. **Transform:** dbt creates staging views and mart tables in BigQuery. The included marts are `dim_clientes`, `fact_credito`, and `kpi_performance_geral`.
4. **Consume:** The KPI mart reports customer investment totals, active loan balances, and card spending. The Ruby CLI queries the top five customers by net investment less active loan balance, then applies a simple customer segment label.

The segment label is an illustrative rule based on investment balance. It is not a credit score or a lending recommendation. Customer names are masked unless `ALLOW_PII=true`.

## Repository Structure

```text
.
├── .github/workflows/ci.yml       # GitHub Actions workflow
├── airflow_infra/                 # Airflow and metadata database Compose setup
├── bank_dbt/                      # dbt project, sources, tests, and models
├── config/                        # Ingestion table and schema configuration
├── dags/                          # Airflow DAG and ingestion entry point
├── docs/                          # Execution evidence screenshots
├── ruby_app/                      # BigQuery command-line consumer
├── scripts/reset_dados.py          # Creates and seeds local demo source tables
├── src/ingestion/                 # Extraction, validation, and BigQuery loading
├── src/utils/                     # Logging, metrics, and validation helpers
├── tests/                         # Python unit tests
├── .env.example                   # Local configuration template
└── docker-compose.yaml            # PostgreSQL source database
```

## Prerequisites

- Docker Desktop with Docker Compose
- A Google Cloud project with BigQuery enabled
- A Google Cloud service account JSON key with permissions to create and query the required BigQuery datasets and tables
- Git
- Python 3.11 for optional local tooling

Do not commit credentials, `.env` files, or service account keys. The repository ignores `.env` and the `secrets/` directory.

## Configuration

From the repository root, create the local environment file and credentials directory:

```powershell
Copy-Item .env.example .env
New-Item -ItemType Directory -Force secrets
```

Edit `.env` and replace all placeholder values. Set `BIGQUERY_PROJECT_ID` to your Google Cloud project and place the service account key at `secrets/gcp-sa.json`.

The dbt source definition in `bank_dbt/models/sources.yml` currently names the example project `bank-data-mart-2024`. Change its `database` value to the same project ID used in `.env` before running dbt against another project. The dbt profile reads `BIGQUERY_PROJECT_ID` from the environment and uses the `bank_mart` dataset.

Generate a valid Airflow Fernet key and a separate webserver secret key; do not leave the example placeholders in place. With Python and `cryptography` installed, generate a Fernet key with:

```powershell
python -m pip install cryptography
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Use the first value for `AIRFLOW_FERNET_KEY` and the second for `AIRFLOW_WEBSERVER_SECRET_KEY`. If you change the Airflow metadata database credentials, update `AIRFLOW_DB_CONN` to match.

## Run the Pipeline Locally

### 1. Start the source database

Run this from the repository root. Docker Compose reads the root `.env` file automatically.

```powershell
docker compose up -d postgres_source
```

### 2. Start Airflow

```powershell
Set-Location airflow_infra
docker compose --env-file ../.env up -d --build
```

The Airflow web interface is available at [http://localhost:8085](http://localhost:8085). Sign in with `AIRFLOW_ADMIN_USER` and `AIRFLOW_ADMIN_PASSWORD` from `.env`.

Install the dbt packages in the scheduler container before the first DAG run:

```powershell
docker compose --env-file ../.env exec airflow-scheduler bash -c "cd /opt/airflow/dags/bank_dbt && dbt deps"
```

### 3. Create sample source data

The repository includes a script that creates and seeds the four demo source tables. Run it inside the Airflow scheduler container so it uses the configured PostgreSQL connection:

```powershell
docker compose --env-file ../.env exec airflow-scheduler python /opt/airflow/dags/scripts/reset_dados.py
```

**This script truncates the `users`, `loans`, `investments`, and `card_transactions` tables before inserting sample records. Run it only against a disposable demo database.**

### 4. Trigger the DAG

In the Airflow UI, enable `bank_data_pipeline` and trigger a run. The DAG executes ingestion, dbt models, and dbt quality tests in sequence. Monitor the task logs in Airflow.

### 5. Run the Ruby consumer

Return to the repository root and build the CLI image:

```powershell
Set-Location ..
docker build -t bank-data-mart-ruby .\ruby_app
$secretsPath = (Resolve-Path .\secrets).Path
docker run --rm --env-file .env --mount "type=bind,source=$secretsPath,target=/app/secrets,readonly" bank-data-mart-ruby
```

The consumer reads `BIGQUERY_TABLE` from `.env`, which defaults to `bank_mart.kpi_performance_geral`. Keep `ALLOW_PII=false` unless displaying full names is appropriate for your environment.

## CI Workflow

The GitHub Actions workflow at `.github/workflows/ci.yml` runs the Python unit tests on pushes and pull requests. It also contains optional dbt compile and dbt test jobs gated by repository secrets. Review the workflow's expected secret names and environment mappings before configuring BigQuery credentials in GitHub.

Local documentation changes do not run CI. A workflow run occurs only after the repository receives a push or pull request.

## Operational Notes

- The source PostgreSQL service and the Airflow metadata PostgreSQL service are separate containers with separate data volumes.
- Airflow connects to the source database through `host.docker.internal:5433`, as configured in `.env`.
- The service account key is mounted read-only into the Airflow and Ruby containers.
- Run `dbt deps` in the Airflow scheduler container after setup and whenever dbt package dependencies change.
- Ingestion behavior, required columns, date handling, and merge settings are controlled by the YAML files under `config/`.
- The Python tests cover selected ingestion helpers; they do not validate access to a live BigQuery project.

## Troubleshooting

| Issue | Checks |
| --- | --- |
| Airflow is unavailable on port 8085 | Check `docker compose ps` and the Airflow webserver logs from `airflow_infra`. |
| Source connection fails | Confirm the source container is healthy, port `5433` is available, and PostgreSQL variables in `.env` match. |
| BigQuery authentication fails | Confirm `secrets/gcp-sa.json` exists, the mounted path is correct, the key is valid, and the service account has the required permissions. |
| dbt cannot find source tables | Check the project ID and dataset in `bank_dbt/models/sources.yml` and confirm ingestion completed successfully. |
| dbt reports missing packages | Run `dbt deps` from the `bank_dbt` directory in the Airflow environment. |

## Execution Evidence

### Airflow Pipeline

![Airflow pipeline execution](docs/airflow_success.PNG)

### BigQuery Data Mart

![BigQuery data mart preview](docs/bigquery.PNG)

### Ruby CLI Output

![Ruby command-line output](docs/ruby_terminal.PNG)
