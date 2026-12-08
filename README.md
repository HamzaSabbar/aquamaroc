# AquaMaroc — Water Resources Data Pipeline

An academic data engineering project that collects Moroccan dam indicators and weather observations, validates and transforms them, and loads them into PostgreSQL for downstream analysis.

## Architecture

```mermaid
flowchart LR
    A[Water data] --> C[Ingestion]
    B[Weather data] --> C
    C --> D[Cleaning and quality checks]
    D --> E[(PostgreSQL)]
    F[Apache Airflow] --> C
```

**Stack:** Python · Pandas · PostgreSQL · Apache Airflow · Docker Compose.

## Repository

- `aquamaroc/src/`: ingestion, cleaning, transformation, loading and pipeline.
- `aquamaroc/airflow/`: scheduling and container configuration.
- `aquamaroc/sql/schema.sql`: database schema.
- `aquamaroc/data/reference/`: dam reference data.

## Local setup

```bash
cd aquamaroc
python -m venv .venv
# Activate the environment for your operating system.
pip install -r requirements.txt
cp .env.example .env
```

Fill in your own PostgreSQL connection settings; never commit `.env`. Initialize the database using `sql/schema.sql`. Run the water-data pipeline from the project directory with `python src/pipeline.py`. The Airflow DAG and Docker Compose configuration are in `airflow/`. Before starting Airflow, create a separate local environment file:

```bash
cd airflow
cp .env.example .env
```

Generate two distinct values for `AIRFLOW__API__SECRET_KEY` and `AIRFLOW__API_AUTH__JWT_SECRET` (run `python -c "import secrets; print(secrets.token_hex(32))"` twice). Generate a Fernet key with `python -c "import base64, secrets; print(base64.urlsafe_b64encode(secrets.token_bytes(32)).decode())"`. Set the values in `airflow/.env`; do not commit them. On Linux set `AIRFLOW_UID` to the local user ID. Configure the PostgreSQL connection in the parent project's `.env` before scheduling the workflow. The checked-in Airflow configuration does not contain the runtime API or JWT secret.

## Scope and limitations

This repository demonstrates ingestion, data-quality checks, database loading and orchestration. It does not claim production deployment or audited data completeness. Weather and dam data are external sources; verify applicable reuse terms before redistribution.
