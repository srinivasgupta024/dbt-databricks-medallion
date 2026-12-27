# dbt + Databricks Medallion Lakehouse Pipeline

A medallion-architecture (Bronze / Silver / Gold) analytics engineering project built with **dbt Core** and **Databricks Unity Catalog**. It demonstrates modular SQL transformations, custom Jinja macros, SCD Type 2 snapshots, seeds, and automated data quality tests.

## Architecture

```mermaid
flowchart LR
    subgraph SRC["Source Layer (Unity Catalog: source)"]
        fs["fact_sales"]
        fr["fact_returns"]
        dc["dim_customer"]
        dp["dim_product"]
        ds["dim_store"]
        dd["dim_date"]
        it["items"]
    end

    subgraph BRZ["Bronze Layer (schema: bronze)"]
        bc["bronze_customer (table)"]
        bd["bronze_date (view)"]
        bp["bronze_product (view)"]
        br["bronze_returns (table)"]
        bs["bronze_sales (table)"]
        bst["bronze_store (table)"]
        lk["lookup seed"]
    end

    subgraph SLV["Silver Layer (schema: silver)"]
        ss["silver_salesinfo (table)<br/>Sales × Customer × Product<br/>gross_amount via multiply macro"]
    end

    subgraph GLD["Gold Layer (schema: gold)"]
        sgi["source_gold_items (table)<br/>Latest deduplicated items"]
        snap["gold_items_snapshot<br/>SCD Type 2 (timestamp)"]
    end

    fs --> bs
    fr --> br
    dc --> bc
    dp --> bp
    ds --> bst
    dd --> bd
    it --> sgi

    bs --> ss
    bc --> ss
    bp --> ss
    sgi --> snap
```

## Project Structure

```text
dbt-databricks-medallion/
├── .github/workflows/ci.yml      # YAML & Python syntax validation on push/PR
├── analyses/                     # Ad-hoc exploratory & Jinja SQL analyses
│   ├── 1_explore.sql
│   ├── jinja_1.sql
│   ├── jinja_2.sql
│   ├── query_jinja.sql
│   └── tag_var.sql
├── macros/
│   ├── generate_schema.sql       # Custom generate_schema_name override (clean schema names)
│   └── multiply.sql              # Reusable multiplication macro used in Silver layer
├── models/
│   ├── source/
│   │   └── sources.yml           # Unity Catalog source definitions (target.catalog.source)
│   ├── bronze/
│   │   ├── bronze_customer.sql
│   │   ├── bronze_date.sql       # Materialized as view
│   │   ├── bronze_product.sql    # Materialized as view
│   │   ├── bronze_returns.sql
│   │   ├── bronze_sales.sql
│   │   ├── bronze_store.sql
│   │   └── properties.yml        # Materialization overrides & column data tests
│   ├── silver/
│   │   └── silver_salesinfo.sql  # Aggregated gross_amount by category and gender
│   └── gold/
│       └── source_gold_items.sql # Deduplicated items feed using row_number()
├── seeds/
│   └── lookup.csv                # Reference lookup seed loaded to bronze schema
├── snapshots/
│   └── gold_items.yml            # SCD Type 2 timestamp snapshot on source_gold_items
├── tests/
│   ├── generic/
│   │   └── non_negitive.sql      # Custom generic test ensuring column values >= 0
│   └── non_negitive_test.sql     # Singular test checking bronze_sales amounts
├── dbt_project.yml               # dbt project & medallion schema configuration
├── profiles.yml.example          # Safe Databricks profile template (env_var placeholders)
├── pyproject.toml                # Python >=3.12, dbt-core, dbt-databricks dependencies
├── uv.lock                       # Locked dependency versions for uv
└── main.py                       # Starter Python entrypoint
```

## Tech Stack

- **Transformation**: dbt Core (`>=1.10.10`) with `dbt-databricks` (`>=1.10.9`)
- **Warehouse / Lakehouse**: Databricks SQL Warehouse & Unity Catalog
- **Language**: SQL, Jinja, YAML, Python (`>=3.12`)
- **Dependency Management**: `uv` (`pyproject.toml` + `uv.lock`)
- **CI**: GitHub Actions (YAML & Python syntax checks)

## Key Features

### Custom Macros
- **`generate_schema_name`** (`macros/generate_schema.sql`): Overrides dbt's default schema concatenation so models land cleanly in `bronze`, `silver`, and `gold` schemas rather than `<target_schema>_<custom_schema>`.
- **`multiply(col1, col2)`** (`macros/multiply.sql`): Reusable arithmetic macro invoked in `silver_salesinfo.sql` to compute `gross_amount`.

### Data Quality Tests
- **Built-in schema tests** (`models/bronze/properties.yml`):
  - `bronze_sales.sales_id`: `unique`, `not_null`
  - `bronze_store.store_sk`: `unique`, `not_null`
  - `bronze_store.store_name`: `accepted_values` (`severity: warn`) for the five MegaMart store locations
- **Custom generic test** (`tests/generic/non_negitive.sql`): Reusable test failing on negative values, applied to `bronze_sales.gross_amount`.
- **Singular test** (`tests/non_negitive_test.sql`): Checks `bronze_sales` for rows where both `gross_amount < 0` and `net_amount < 0`.

### SCD Type 2 Snapshots
- **`gold_items_snapshot`** (`snapshots/gold_items.yml`): Tracks historical changes on `source_gold_items` in the `gold` schema using `strategy: timestamp` on `updatedDate` with `unique_key: id` and `dbt_valid_to_current: to_date('9999-12-31')`.

## Quickstart

### 1. Prerequisites
- Python 3.12+ and [`uv`](https://docs.astral.sh/uv/) (or `pip`)
- Access to a Databricks workspace with Unity Catalog and a SQL Warehouse

### 2. Install Dependencies
```bash
uv sync
```
Or with `pip`:
```bash
pip install dbt-core>=1.10.10 dbt-databricks>=1.10.9
```

### 3. Configure Databricks Profile
Copy the safe template to `profiles.yml` (which is gitignored) and export your environment variables:

```bash
cp profiles.yml.example profiles.yml
```

```bash
export DATABRICKS_HOST="adb-xxxxxxxxxxxxxxxx.xx.azuredatabricks.net"
export DATABRICKS_HTTP_PATH="/sql/1.0/warehouses/xxxxxxxxxxxxxxxx"
export DATABRICKS_TOKEN="your-databricks-personal-access-token"
export DATABRICKS_CATALOG="your_catalog"
export DATABRICKS_SCHEMA="default"
```

### 4. Validate Connection & Run the Pipeline
```bash
# Verify Databricks connectivity
dbt debug --profiles-dir .

# Load reference seeds
dbt seed --profiles-dir .

# Build Bronze, Silver, and Gold models
dbt run --profiles-dir .

# Execute SCD Type 2 snapshot
dbt snapshot --profiles-dir .

# Run built-in, generic, and singular data quality tests
dbt test --profiles-dir .
```

> **Note:** CI in this repository validates YAML and Python syntax only; live Databricks execution requires your workspace credentials and source tables (`fact_sales`, `fact_returns`, `dim_customer`, `dim_product`, `dim_store`, `dim_date`, `items`).

## Future Improvements

- Add `dbt parse` / `dbt compile` in CI using a mock profile so SQL/Jinja syntax is checked on every PR.
- Add incremental materializations for high-volume fact tables (`bronze_sales`, `bronze_returns`).
- Expand Gold layer with business-ready marts (daily revenue, returns rate, store performance).
- Add column-level descriptions and generate static dbt docs (`dbt docs generate`).
- Standardize spelling of the `non_negitive` test macro to `non_negative` (keeping backwards compatibility during migration).

## License

MIT — see [LICENSE](LICENSE).
