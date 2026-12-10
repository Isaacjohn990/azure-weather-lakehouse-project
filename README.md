# 🌦️An Azure Metadata-Driven Weather Lakehouse

An end-to-end, production-style Data Engineering pipeline on Microsoft Azure that ingests live global weather telemetry from the OpenWeather REST API, processes it through a **Medallion Architecture (Bronze → Silver → Gold)** using Delta Lake, and serves a dimensional **Star Schema** to Power BI.



## 🏗️ Architecture Overview
```text
[OpenWeather REST API] ──▶ [Azure Data Factory (Metadata-Driven ELT)] ──▶ [ADLS Gen2: Bronze (Raw JSON)]
                                      │                                              │
                             [Azure Key Vault]                                       ▼
                            (Managed Identity)                        [Azure Databricks (Serverless PySpark)]
                                                                                     │
                                                                      [ADLS Gen2: Silver (Cleansed Delta)]
                                                                                     │
                                                                      [ADLS Gen2: Gold (Star Schema)]
                                                                                     │
                                                                                     ▼
                                                                      [Unity Catalog & Power BI Dashboard]



```


🛠️ Tech Stack & Azure Services
```text
• Orchestration & Ingestion: Azure Data Factory (ADF) with parameter-driven datasets, Lookup, and ForEach loops
• Security & Governance: Azure Key Vault, System-Assigned Managed Identities, and Unity Catalog External Locations (zero hardcoded secrets or storage keys)
• Data Lake Storage: Azure Data Lake Storage Gen2 (bronze, silver, gold containers)
• Compute & Transformation: Azure Databricks (Serverless Compute), PySpark, and Delta Lake (MERGE upserts & Window deduplication)
• Data Modeling & BI: Kimball Star Schema (dim_city, dim_date, fact_weather_hourly) & Power BI Desktop

```

## 📂 Repository Structure

```text
├── adf/                            # Auto-synced ADF pipelines, datasets & linked services
├── databricks/
│   ├── 01_bronze_to_silver.ipynb   # JSON flattening, schema casting, deduplication & Delta MERGE
│   └── 02_silver_to_gold.ipynb     # Star Schema modeling, derived metrics & Unity Catalog registration
├── metadata/
│   └── cities.csv                  # Control table driving multi-city API ingestion
├── powerbi/
│   └── skypulse_weather_dashboard.pbix
└── docs/                           # Architecture & dashboard screenshots
```


🚀 Key Engineering Highlights

'''text
1. Zero-Secret Security: ADF authenticates to Azure Key Vault via Managed Identity to retrieve the OpenWeather API key dynamically at runtime, while Databricks accesses ADLS Gen2 through a Unity Catalog Access Connector.
2. Metadata-Driven Scalability: Adding new global cities requires only a new row in cities.csv—zero pipeline code changes needed.
3. Idempotent Delta Lake Pipelines: Implemented Window-based deduplication and Delta MERGE upserts across Silver and Gold layers to prevent duplicate records across scheduled runs.
4. Dimensional Star Schema: Modeled dim_city, dim_date, and fact_weather_hourly with derived business flags (heat_alert_flag, high_wind_flag, comfort_category) for fast BI slicing.

```




