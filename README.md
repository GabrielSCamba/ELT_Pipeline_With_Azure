# Stock Market ELT Pipeline on Azure (Data Factory + Databricks + Delta Lake)

![Azure Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?logo=microsoftazure&logoColor=white)
![Azure Data Lake](https://img.shields.io/badge/ADLS%20Gen2-0078D4?logo=microsoftazure&logoColor=white)
![Azure Key Vault](https://img.shields.io/badge/Azure%20Key%20Vault-0078D4?logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white)

An end-to-end **ELT pipeline** that ingests daily stock quotes and company profiles of ~50 large-cap companies from the
[Financial Modeling Prep](https://site.financialmodelingprep.com/) API, processes them through a **medallion architecture**
(Bronze → Silver → Gold) on Azure Data Lake Storage Gen2, and delivers a **star schema in Delta Lake format ready to be
consumed by a BI dashboard** (Power BI or Databricks SQL).

---

## Table of Contents
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Pipeline Orchestration](#pipeline-orchestration)
- [Medallion Layers](#medallion-layers)
- [Gold Data Model](#gold-data-model)
- [Data Quality](#data-quality)
- [Consuming the Gold Layer](#consuming-the-gold-layer)
- [How to Run](#how-to-run)
- [Design Decisions](#design-decisions)
- [Next Steps](#next-steps)
- [References](#references)

---

## Architecture

```mermaid
flowchart LR
    API["FMP REST API<br/>(profile + historical prices)"]
    KV["Azure Key Vault<br/>(API key)"]

    subgraph ADF["Azure Data Factory (orchestration)"]
        COPY["Copy activities"]
    end

    subgraph ADLS["Azure Data Lake Storage Gen2"]
        B[("bronze<br/>raw JSON")]
        S[("silver<br/>Delta")]
        G[("gold<br/>Delta star schema")]
    end

    subgraph DBX["Azure Databricks (PySpark)"]
        N1["Bronze_to_Silver"]
        N2["Silver_To_Gold"]
        N3["Validation_Gold"]
    end

    BI["Dashboard<br/>(Power BI / Databricks SQL)"]

    KV -. secret .-> COPY
    API --> COPY --> B
    B --> N1 --> S
    S --> N2 --> G
    G --> N3
    G --> BI
```

| Step | What happens |
|---|---|
| **Extract & Load** | Data Factory retrieves the API key from Key Vault (managed identity) and copies the raw API responses into the `bronze` container. |
| **Transform** | Databricks notebooks clean and type the data (`silver`) and model it as a star schema enriched with financial metrics (`gold`). |
| **Validate** | A data quality gate checks the Gold tables and fails the pipeline if any critical rule is broken. |
| **Serve** | The dashboard reads the Gold Delta tables directly from the Data Lake (or through a Databricks SQL Warehouse). |

---

## Tech Stack

| | Service | Role |
|---|---|---|
| <img src="docs/logos/adf-logo.png" width="24"/> | **Azure Data Factory** | Orchestration, API ingestion, scheduling and monitoring |
| <img src="docs/logos/databricks-logo.png" width="24"/> | **Azure Databricks (PySpark)** | Transformations, data modeling and data quality |
| <img src="docs/logos/data_lake-logo.png" width="24"/> | **Azure Data Lake Storage Gen2** | Storage of the Bronze / Silver / Gold layers |
| <img src="docs/logos/key_vault-logo.svg" width="24"/> | **Azure Key Vault** + **Databricks Secret Scope** | Secrets management (no credentials in code) |
| | **Delta Lake** | ACID table format for Silver and Gold |

---

## Repository Structure

```
├─ 📂 data-factory                  # ADF resources (synced through ADF Git integration)
│  ├─ 📂 dataset
│  │  ├─ ds_fmp_profile.json          # REST source: /profile
│  │  ├─ ds_fmp_historical.json       # REST source: /historical-price-full
│  │  ├─ ds_datalake_profile.json     # Bronze sink (JSON)
│  │  └─ ds_datalake_historical.json  # Bronze sink (JSON)
│  ├─ 📂 factory
│  │  └─ df-elt-project.json
│  ├─ 📂 linkedService
│  │  ├─ ls_fmp_api.json
│  │  ├─ ls_keyvault.json
│  │  ├─ ls_datalake_raw.json
│  │  └─ ls_databricks_ws.json
│  ├─ 📂 pipeline
│  │  └─ pl_stock_analyses.json       # Main pipeline
│  └─ publish_config.json
├─ 📂 databricks
│  ├─ Config.ipynb                    # Shared config: ADLS auth + layer paths
│  ├─ Bronze_to_Silver.ipynb          # Flatten, clean, type, deduplicate
│  ├─ Silver_To_Gold.ipynb            # Star schema + financial metrics
│  └─ Validation_Gold.ipynb           # Data quality gate
├─ 📂 docs                            # Screenshots and logos
└─ README.md
```

---

## Pipeline Orchestration

The pipeline `pl_stock_analyses` runs end to end in Data Factory:

```mermaid
flowchart LR
    A["Web<br/>Get API Key"] --> B["Copy<br/>Profile"] --> C["Copy<br/>Historical"]
    C --> D["Notebook<br/>Bronze_to_Silver"] --> E["Notebook<br/>Silver_To_Gold"] --> F["Notebook<br/>Validation_Gold"]
```

**Pipeline parameters**

| Parameter | Default | Description |
|---|---|---|
| `tickers` | `MSFT,NVDA,AAPL,...` (49 tickers) | Comma-separated list of symbols to ingest |
| `history_days` | `1250` | Number of trading days of history (~5 years) |

**Security and resilience**
- The API key is read from **Key Vault** using the factory's **managed identity**, always resolving the latest secret version.
- `secureOutput` on the Key Vault activity and `secureInput` on the copy activities keep the API key out of the run logs.
- Every activity has retries configured to tolerate transient API/cluster failures.
- Databricks authenticates to the Data Lake with a key stored in a **Databricks Secret Scope** backed by Key Vault.

---

## Medallion Layers

| Layer | Format | Content |
|---|---|---|
| **Bronze** | JSON | Raw API responses, exactly as received (`profile/`, `historical/`). |
| **Silver** | Delta | Flattened, `snake_case` columns, explicit data types, empty strings → `NULL`, invalid records removed, deduplicated by business key, `_processed_at` audit column. |
| **Gold** | Delta | Star schema (`dim_company`, `dim_date`, `fact_quote`) enriched with metrics, validated and ready for BI. |

<p align="center">
  <img src="docs/bronze-folders.png" alt="Bronze folders" width="420"/>
  <img src="docs/gold-folders.png" alt="Gold folders" width="420"/><br>
  <em>Bronze and Gold containers in ADLS Gen2</em>
</p>

---

## Gold Data Model

```mermaid
erDiagram
    dim_company ||--o{ fact_quote : ticker
    dim_date    ||--o{ fact_quote : date_key

    dim_company {
        string ticker PK
        string company_name
        string sector
        string industry
        string country
        string ceo_name
        string exchange
        string currency
        bigint market_cap
        date   ipo_date
        string website
    }
    dim_date {
        int     date_key PK "yyyyMMdd"
        date    date
        int     year
        int     quarter
        int     month
        string  month_name
        string  year_month
        int     week_of_year
        int     day
        int     day_of_week
        string  week_day
        boolean is_weekend
    }
    fact_quote {
        string ticker FK
        int    date_key FK
        date   date
        double open
        double high
        double low
        double close
        double adj_close
        bigint volume
        double vwap
        double daily_return_pct
        double price_range
        double moving_avg_20d
        double moving_avg_50d
        double moving_avg_200d
        double volatility_20d
    }
```

- **`dim_date`** is a continuous calendar (weekends and holidays included) from the first quote to the current date, which makes the time-intelligence features of BI tools (YTD, MoM, etc.) work out of the box.
- **`fact_quote`** grain: one row per ticker per trading day. Metrics that require window functions are pre-computed in Spark, so the dashboard only needs simple aggregations:

| Metric | Definition |
|---|---|
| `daily_return_pct` | `(adj_close / previous adj_close − 1) × 100` (adjusted for splits and dividends) |
| `price_range` | `high − low` (intraday amplitude) |
| `moving_avg_20d / 50d / 200d` | Simple moving average of `close` (NULL until the window is complete) |
| `volatility_20d` | Standard deviation of `daily_return_pct` over the last 20 trading days |

---

## Data Quality

[Validation_Gold.ipynb](databricks/Validation_Gold.ipynb) is a **quality gate**: if a critical check fails, it raises an exception, the Data Factory activity fails and the problem is visible in the pipeline monitoring before it reaches the dashboard.

| Check | Tables | Severity |
|---|---|---|
| Table is not empty | all | critical |
| No NULLs in key / mandatory columns | all | critical |
| Primary key uniqueness (`ticker`, `date_key`, `ticker + date_key`) | all | critical |
| Referential integrity (`fact_quote` → `dim_company`, `dim_date`) | `fact_quote` | critical |
| Business rules: `high >= low`, prices `> 0`, `volume >= 0` | `fact_quote` | critical |
| Freshness: last quote at most N days old | `fact_quote` | warning |

The notebook also displays a report with the result of every check.

---

## Consuming the Gold Layer

The Gold layer is a set of Delta tables already modeled as a star schema, so a dashboard can connect to it directly.

### Option 1 – Power BI reading Delta from the Data Lake (no compute cost)
In Power BI Desktop, use **Get Data → Blank Query** and create one query per table:

```powerquery
let
    Source = AzureStorage.DataLake(
        "https://datalakeetlproject.dfs.core.windows.net/gold/fact_quote",
        [HierarchicalNavigation = true]
    ),
    Table = DeltaLake.Table(Source)
in
    Table
```

Repeat for `dim_company` and `dim_date`, then create the relationships:
- `dim_company[ticker]` 1 → * `fact_quote[ticker]`
- `dim_date[date_key]` 1 → * `fact_quote[date_key]`, and mark `dim_date` as the **date table**.

### Option 2 – Databricks SQL Warehouse
Run `Silver_To_Gold` with the widget `register_tables = true` (and optionally change `gold_schema`). The tables are registered in the metastore
and can be queried with SQL or used through the **Azure Databricks connector** in Power BI:

```sql
SELECT c.sector, d.year_month, AVG(f.daily_return_pct) AS avg_daily_return
FROM stock_gold.fact_quote f
JOIN stock_gold.dim_company c ON c.ticker = f.ticker
JOIN stock_gold.dim_date d    ON d.date_key = f.date_key
GROUP BY c.sector, d.year_month
ORDER BY d.year_month;
```

**Dashboard ideas:** price evolution with moving averages, cumulative return by company/sector, volatility ranking, traded volume by month, market cap by sector/country.

---

## How to Run

1. **Azure resources** – create a Resource Group with: Storage Account (ADLS Gen2, hierarchical namespace enabled) with the `bronze`, `silver` and `gold` containers; Key Vault; Data Factory; Databricks workspace.
2. **Secrets**
   - Store the FMP API key in Key Vault as `fmp-api-key` and grant the Data Factory managed identity the *Key Vault Secrets User* role.
   - Create a Databricks secret scope (default name `myscope`) containing the storage account access key (default key `accesskey`).
3. **Databricks** – create a cluster (a single node is enough) and import the 4 notebooks from [databricks/](databricks/) into the **same workspace folder** (`Config` is loaded by the others with `%run ./Config`).
4. **Data Factory** – connect the factory to this repository (Git integration, root folder `/data-factory`) or recreate the resources from the JSON files. Update the notebook paths, the Databricks linked service (workspace URL / cluster) and the Key Vault URL with your values.
5. **Run** – trigger `pl_stock_analyses` (manually or with a schedule trigger, e.g. every weekday after market close).

The notebook defaults (`storage_account`, `secret_scope`, `secret_key`, `register_tables`, `gold_schema`, `max_staleness_days`) are Databricks widgets and can be overridden through the `baseParameters` of the Data Factory notebook activities.

---

## Design Decisions

- **ELT instead of ETL** – data lands untouched in Bronze; all transformations happen inside the lake, so any layer can be rebuilt from the raw data.
- **Delta Lake** – ACID writes and schema enforcement for Silver and Gold, and native support in Power BI and Databricks SQL.
- **Serving straight from the lake** – the Gold layer is modeled and validated in Delta, so no extra data warehouse is needed to serve the dashboard, which keeps the architecture simpler and cheaper.
- **Pre-computed metrics** – window-based metrics are calculated once in Spark instead of in DAX on every dashboard refresh.
- **Quality gate before serving** – the validation step blocks inconsistent data from reaching the dashboard.
- **Full refresh** – given the small volume (~60k rows), each run overwrites the tables, which keeps the pipeline idempotent.

---

## Next Steps

- Build the Power BI dashboard on top of the Gold layer.
- Incremental loads with Delta `MERGE` instead of full refresh.
- Migrate to the FMP `/stable` endpoints (FMP is phasing out the legacy `/api/v3` endpoints for new accounts).
- Replace the storage account key with a Unity Catalog external location / service principal.
- Alerts on pipeline failure (Azure Monitor action group) and persisting the data quality report as a Delta table.
- CI/CD for Data Factory (ARM templates) and Databricks (Asset Bundles).

---

## References

- [Azure Data Factory documentation](https://learn.microsoft.com/en-us/azure/data-factory/)
- [Use Azure Key Vault secrets in pipeline activities](https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-azure-key-vault-secrets-pipeline-activities)
- [Azure Databricks documentation](https://learn.microsoft.com/en-us/azure/databricks/)
- [Databricks secret scopes](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/example-secret-workflow)
- [Azure Data Lake Storage Gen2](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction)
- [Delta Lake connector for Power BI (`DeltaLake.Table`)](https://learn.microsoft.com/en-us/powerquery-m/deltalake-table)
- [Financial Modeling Prep API](https://site.financialmodelingprep.com/developer/docs)
- [DP-700T00 Microsoft training](https://learn.microsoft.com/en-us/training/courses/dp-700t00)

---

## Author

**Gabriel Camba** – [GitHub](https://github.com/GabrielSCamba)
