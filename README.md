# Alvin David

**Data Engineer | Azure Databricks · Azure Data Factory · PySpark**

I build data pipelines that turn raw files and events into reliable, analytics-ready tables. At Cognizant, I developed and supported Talend ETL workflows using AWS S3, Amazon Redshift, REST APIs and SQL. My Azure builds cover batch ingestion, lakehouse modeling and real-time streaming.

<p align="center">
  <a href="https://linkedin.com/in/alvindavid225">LinkedIn</a> ·
  <a href="mailto:alvindavid225@gmail.com">Email</a> ·
  <a href="https://github.com/AlvinDavid225/professional-certifications">Certifications</a> ·
  <a href="#featured-projects">Explore projects</a>
</p>

![Data platform flow from source data through orchestration and a lakehouse to analytics](assets/platform-flow.svg)

## Featured projects

### [MediNexus Healthcare Platform](https://github.com/AlvinDavid225/medinexus-azure-data-platform)

**Metadata-driven ingestion · Azure lakehouse**

**5 sources · 8 metadata mappings · 3 Gold tables**

Reusable ADF pipelines load PostgreSQL and partner CSV data into a Delta Lake Medallion Architecture. Azure SQL control tables drive full and incremental loads, with audit tracking and Gold reporting tables.

<details>
<summary>Explore the architecture and implementation</summary>

```mermaid
flowchart LR
    S[PostgreSQL and partner CSV] --> A[Azure Data Factory]
    C[Azure SQL control tables] --> A
    A --> B[Bronze Delta]
    B --> P[PySpark on Databricks]
    P --> V[Silver Delta]
    V --> G[Gold reporting tables]
    G --> R[Databricks dashboards and Genie]
```

- Track watermarks and audit records for incremental processing.
- Use Unity Catalog for governed Delta tables and managed identity for storage access.
- Send run notifications with Logic Apps and use GitHub CI/CD for deployment.

[Open the platform repository](https://github.com/AlvinDavid225/medinexus-azure-data-platform)

</details>

### [NYC Yellow Taxi Pipeline](https://github.com/AlvinDavid225/nyc-taxi-azure-databricks-pipeline)

**38.3M trips · 12 Parquet files · 8 quality rules**

Built a Databricks batch pipeline that corrected an INT64/INT32 schema mismatch affecting 92% of rows and filtered 2.7M invalid records.

<details>
<summary>Explore the Spark optimizations</summary>

- Used file-level ingestion and explicit casting to handle the schema mismatch.
- Addressed Manhattan's 88% trip skew with four-bucket salting and broadcast a 265-row zone lookup.
- Partitioned Silver data, applied Z-ORDER to Gold KPI tables and delivered reporting through Power BI.

[Open the taxi repository](https://github.com/AlvinDavid225/nyc-taxi-azure-databricks-pipeline)

</details>

### [Fleet Telemetry Streaming](https://github.com/AlvinDavid225/azure-databricks-real-time-streaming)

**163K+ simulated events · 10 vehicles · 3 streaming queries**

Streamed GPS telemetry through Azure Event Hubs and PySpark Structured Streaming, using tumbling windows and stream-static joins to maintain current vehicle alerts.

<details>
<summary>Explore the streaming design</summary>

- Run Bronze, Silver and Gold streaming queries with checkpoints and watermarks.
- Use `foreachBatch` and Delta Lake `MERGE` for idempotent alert updates.
- Surface fleet status in a Databricks AI/BI dashboard.

[Open the streaming repository](https://github.com/AlvinDavid225/azure-databricks-real-time-streaming)

</details>

### [Azure Databricks E-Commerce Lakehouse](https://github.com/AlvinDavid225/azure-databricks-ecommerce-lakehouse)

**1.5M+ records · 9 CSV files · 5 Gold tables**

Turned Brazilian e-commerce data into a governed star schema with Delta constraints, idempotent `MERGE` loads and a daily Databricks Workflow.

<details>
<summary>Explore the lakehouse design</summary>

- Clean and validate orders, payments and other source tables across Bronze, Silver and Gold.
- Optimize Gold tables with `OPTIMIZE` and `Z-ORDER`, and govern external tables with Unity Catalog.
- Orchestrate a three-task workflow that refreshes the AI/BI dashboard.

[Open the e-commerce repository](https://github.com/AlvinDavid225/azure-databricks-ecommerce-lakehouse)

</details>

## More to explore

[ADF Real-World Scenarios](https://github.com/AlvinDavid225/ADF-Real-World-Scenarios) is a guide to 11 pipeline patterns, including watermark loads, event triggers, parameterization and error logging.

## Technical toolkit

| Area | Tools and techniques |
| --- | --- |
| Processing | SQL, Python, PySpark, Apache Spark, Structured Streaming |
| Azure | Azure Databricks, Azure Data Factory, ADLS Gen2, Event Hubs, Azure SQL Database |
| Lakehouse | Delta Lake, Unity Catalog, Medallion Architecture, Databricks Workflows, AI/BI |
| Engineering | ETL/ELT, incremental loads, data quality, dimensional modeling, Spark tuning |
| Production tools | Talend, AWS S3, Amazon Redshift, Git, GitHub |

## Certifications

Microsoft Azure Fundamentals (AZ-900) · Azure Data Fundamentals (DP-900) · Azure AI Fundamentals (AI-900)

[View certification details](https://github.com/AlvinDavid225/professional-certifications)

---

These are independent portfolio projects using public, simulated or demonstration data. MediNexus was implemented in my own Azure subscription based on a published reference architecture.

**For data engineering opportunities**, [connect on LinkedIn](https://linkedin.com/in/alvindavid225) or [send me an email](mailto:alvindavid225@gmail.com).
