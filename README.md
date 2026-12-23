<p align="center"><a href="https://linkedin.com/in/alvindavid225"><picture><source media="(max-width: 640px)" srcset="assets/intro-phone.svg"><img src="assets/intro.svg" width="846" align="top" alt="Alvin David, Azure Databricks Data Engineer. Azure Databricks, PySpark, Delta Lake, Azure Data Factory, Advanced SQL, Python."></picture></a><a href="#how-i-solved-them"><picture><source media="(max-width: 640px)" srcset="assets/medallion-phone.svg"><img src="assets/medallion.svg" width="846" align="top" alt="Medallion architecture: ingest, Bronze, Silver, Gold and serve, governed with Unity Catalog"></picture></a><a href="https://github.com/AlvinDavid225/azure-databricks-ecommerce-lakehouse"><picture><source media="(max-width: 640px)" srcset="assets/lakehouse-phone.svg"><img src="assets/lakehouse.svg" width="846" align="top" alt="Medallion lakehouse on Azure Databricks, 1.5M+ records. Turned 9 raw CSV files into one governed star schema that is safe to rerun. Uses Azure Databricks, PySpark, Delta Lake, Unity Catalog, Delta MERGE, Z-ORDER, Star schema, Workflows."></picture></a><a href="https://github.com/AlvinDavid225/azure-databricks-real-time-streaming"><picture><source media="(max-width: 640px)" srcset="assets/streaming-phone.svg"><img src="assets/streaming.svg" width="846" align="top" alt="Real-time streaming with PySpark, 163K+ events. Keeps one current alert per vehicle, even when a batch is replayed. Uses Structured Streaming, Event Hubs (Kafka), Azure Databricks, Delta Lake, foreachBatch + MERGE, Watermarks."></picture></a><a href="https://github.com/AlvinDavid225/nyc-taxi-azure-databricks-pipeline"><picture><source media="(max-width: 640px)" srcset="assets/tuning-phone.svg"><img src="assets/tuning.svg" width="846" align="top" alt="Spark performance tuning at scale, 38.3M rows. Recovered 92% of rows from a schema mismatch and balanced an 88% data skew. Uses PySpark, Azure Databricks, Delta Lake, Key Vault, Salting, Broadcast join, Z-ORDER, Power BI."></picture></a><a href="https://github.com/AlvinDavid225/medinexus-azure-data-platform"><picture><source media="(max-width: 640px)" srcset="assets/ingestion-phone.svg"><img src="assets/ingestion.svg" width="846" align="top" alt="Metadata-driven ADF and Databricks pipeline, 3 load types. One control table drives full, append and merge loads for five datasets. Uses Azure Data Factory, Azure Databricks, PySpark, Azure SQL, Unity Catalog, Delta MERGE, Incremental loads."></picture></a><a href="https://linkedin.com/in/alvindavid225"><picture><source media="(max-width: 640px)" srcset="assets/experience-phone.svg"><img src="assets/experience.svg" width="846" align="top" alt="Production experience: 3 years at Cognizant, 20+ pipelines, 25 vendor and brand feeds, SQL, AWS S3, Amazon Redshift"></picture></a><a href="https://github.com/AlvinDavid225/professional-certifications"><picture><source media="(max-width: 640px)" srcset="assets/certifications-phone.svg"><img src="assets/certifications.svg" width="846" align="top" alt="4 certifications: AZ-900, DP-900, AI-900 and AWS Certified Cloud Practitioner (May 2023 to May 2026)"></picture></a></p>

<p align="center"><a href="https://linkedin.com/in/alvindavid225"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="mailto:alvindavid225@gmail.com"><b>alvindavid225@gmail.com</b></a></p>

## Skills

| Area | What I use |
|---|---|
| **Databricks and Spark** | Azure Databricks, Apache Spark, PySpark, Spark SQL, Structured Streaming, Databricks Workflows, AI/BI |
| **Lakehouse** | Delta Lake, Medallion Architecture, Unity Catalog, Delta MERGE, OPTIMIZE and Z-ORDER, Delta constraints, time travel |
| **Azure** | Azure Data Factory, ADLS Gen2, Event Hubs, Azure SQL Database, Key Vault, Logic Apps |
| **Spark tuning** | Broadcast joins, salting for skew, partitioning, explicit schemas |
| **Languages** | Python, SQL (window functions, multi-table joins, query optimization) |
| **Data engineering** | ETL and ELT, incremental loads, watermarking, idempotent pipelines, data quality, star schema |
| **Also** | AWS S3, Amazon Redshift, REST APIs, Power BI, Git and GitHub |

## How I solved them

<details>
<summary><b>E-Commerce Lakehouse:</b> how do you make a rerun safe?</summary>
<br>

Orders and payments load with Delta `MERGE`. Payments match on order ID and payment sequence, because one order can have several payments.

- Delta constraints reject invalid prices, payments and review scores.
- The Gold layer has one fact table and four dimensions.
- A scheduled Databricks Workflow completes in about 10 minutes.

**Stack:** Databricks Workflows, PySpark, Delta Lake, Unity Catalog, Databricks AI/BI

</details>

<details>
<summary><b>Fleet Telemetry:</b> how do you avoid duplicate alerts in a stream?</summary>
<br>

Events arrive through Azure Event Hubs. The Gold stream uses `foreachBatch` with a Delta `MERGE`, so a replayed batch updates the vehicle's row instead of adding another one.

- Three streams run together for Bronze, Silver and Gold.
- Silver uses watermarks and one-minute tumbling windows.
- A broadcast stream-static join adds driver and route details.

**Stack:** Python, Event Hubs, Structured Streaming, Delta Lake, Databricks AI/BI

</details>

<details>
<summary><b>NYC Taxi:</b> why did 92% of the rows go missing?</summary>
<br>

January stored location IDs as INT64 and the other months used INT32, so most rows landed in `_rescued_data`. I read each monthly file separately and cast the types before combining them.

- Eight quality rules removed 2.7M invalid rows.
- Four-bucket salting split the Manhattan group, which held 88% of trips.
- Broadcasting a 265-row zone table avoided shuffling 35M rows.

**Stack:** Databricks, PySpark, Delta Lake, ADLS Gen2, Key Vault, Power BI

</details>

<details>
<summary><b>MediNexus:</b> how can one pipeline load every table differently?</summary>
<br>

Each source has a row in an Azure SQL control table. Azure Data Factory reads that row, then runs a full, append or merge load through shared Databricks notebooks.

- Watermarks track what has already been loaded.
- Audit rows record the status and row count of every table in a run.
- Logic Apps emails a summary when the run ends.

**Code:** [ADF pipelines](https://github.com/AlvinDavid225/medinexus-azure-data-factory) · [Databricks notebooks](https://github.com/AlvinDavid225/medinexus-adb-repo)

**Stack:** Data Factory, Databricks, Azure SQL, PostgreSQL, Unity Catalog, Key Vault

</details>

**More:** [ADF Real-World Scenarios](https://github.com/AlvinDavid225/ADF-Real-World-Scenarios), a guide to 11 pipeline patterns.

<sub>The four builds are independent portfolio projects using public, simulated or demonstration data. MediNexus was implemented in my own Azure subscription and is based on a published reference architecture.</sub>
