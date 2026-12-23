<p align="center"><a href="https://linkedin.com/in/alvindavid225"><picture><source media="(max-width: 640px)" srcset="assets/header-phone.svg"><img src="assets/header.svg" width="846" align="top" alt="Alvin David, Data Engineer. 3 years of production ETL at Cognizant."></picture></a><a href="https://github.com/AlvinDavid225/medinexus-azure-data-platform"><picture><source media="(max-width: 640px)" srcset="assets/medinexus.svg"><img src="assets/row-medinexus.svg" width="846" align="top" alt="MediNexus Healthcare Platform, 5 datasets. Problem: Five datasets, three different ways to load them. Fix: One control table tells the pipeline what to do."></picture></a><a href="https://github.com/AlvinDavid225/azure-databricks-real-time-streaming"><picture><source media="(max-width: 640px)" srcset="assets/fleet.svg"><img src="assets/row-fleet.svg" width="846" align="top" alt="Fleet Telemetry Streaming, 163K+ events. Problem: Replayed batches can create duplicate alerts. Fix: Delta MERGE keeps one current row per vehicle."></picture></a><a href="https://github.com/AlvinDavid225/nyc-taxi-azure-databricks-pipeline"><picture><source media="(max-width: 640px)" srcset="assets/taxi.svg"><img src="assets/row-taxi.svg" width="846" align="top" alt="NYC Taxi Pipeline, 38.3M trips. Problem: A type mismatch diverted 92% of rows. Fix: Cast each file, then salted an 88% skew."></picture></a><a href="https://github.com/AlvinDavid225/azure-databricks-ecommerce-lakehouse"><picture><source media="(max-width: 640px)" srcset="assets/ecommerce.svg"><img src="assets/row-ecommerce.svg" width="846" align="top" alt="E-Commerce Lakehouse, 1.5M+ records. Problem: Nine raw CSV files, no single source of truth. Fix: A governed star schema, refreshed on a schedule."></picture></a><a href="https://github.com/AlvinDavid225/professional-certifications"><picture><source media="(max-width: 640px)" srcset="assets/certs-phone.svg"><img src="assets/certs.svg" width="846" align="top" alt="4 certifications: AZ-900, DP-900, AI-900 and AWS Certified Cloud Practitioner (May 2023 to May 2026)"></picture></a></p>

<p align="center"><a href="https://linkedin.com/in/alvindavid225"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="mailto:alvindavid225@gmail.com"><b>alvindavid225@gmail.com</b></a></p>

## How I solved them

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
<summary><b>E-Commerce Lakehouse:</b> how do you make a rerun safe?</summary>
<br>

Orders and payments load with Delta `MERGE`. Payments match on order ID and payment sequence, because one order can have several payments.

- Delta constraints reject invalid prices, payments and review scores.
- The Gold layer has one fact table and four dimensions.
- A scheduled Databricks Workflow completes in about 10 minutes.

**Stack:** Databricks Workflows, PySpark, Delta Lake, Unity Catalog, Databricks AI/BI

</details>

**More:** [ADF Real-World Scenarios](https://github.com/AlvinDavid225/ADF-Real-World-Scenarios), a guide to 11 pipeline patterns.

<sub>The four builds are independent portfolio projects using public, simulated or demonstration data. MediNexus was implemented in my own Azure subscription and is based on a published reference architecture.</sub>
