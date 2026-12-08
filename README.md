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

Fill in your own PostgreSQL connection settings; never commit `.env`. Initialize the database using `sql/schema.sql`. Run the water-data pipeline from the project directory with `python src/pipeline.py`. The Airflow DAG and its Docker Compose configuration are in `airflow/`; configure the database and containers before scheduling the workflow.

## Scope and limitations

This repository demonstrates ingestion, data-quality checks, database loading and orchestration. It does not claim production deployment or audited data completeness. Weather and dam data are external sources; verify applicable reuse terms before redistribution.
