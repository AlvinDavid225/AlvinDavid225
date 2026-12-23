<p align="center">
  <img src="assets/banner.svg" width="846" alt="Alvin David, Data Engineer. Raw records become ordered Bronze, Silver and Gold tables.">
</p>

<p align="center">
  <a href="https://linkedin.com/in/alvindavid225"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:alvindavid225@gmail.com"><b>Email me</b></a> &nbsp;·&nbsp;
  <a href="#selected-builds"><b>Projects</b></a> &nbsp;·&nbsp;
  <a href="#4-certifications"><b>Certifications</b></a>
</p>

I build pipelines that turn messy files and live events into tables people can trust. I spent three years doing that in production at Cognizant, and I now build end-to-end lakehouses on Azure and Databricks.

## In production at Cognizant

<table>
  <tr>
    <td align="center" width="282"><h3>20+</h3>production Talend ETL jobs developed and supported</td>
    <td align="center" width="282"><h3>25</h3>vendor feeds handled by one metadata-driven framework</td>
    <td align="center" width="282"><h3>5</h3>automated quality checks on each feed before loading</td>
  </tr>
</table>

**Worked with:** Talend, AWS S3, Amazon Redshift, REST APIs and SQL

## Selected builds

Each card shows the engineering problem behind the project. Click one to open its repository.

<p align="center">
  <a href="https://github.com/AlvinDavid225/medinexus-azure-data-platform"><img src="assets/medinexus.svg" width="412" alt="MediNexus Healthcare Platform: 5 datasets from 2 source systems, one metadata-driven framework with full, append and merge loads"></a>
  <a href="https://github.com/AlvinDavid225/azure-databricks-real-time-streaming"><img src="assets/fleet.svg" width="412" alt="Fleet Telemetry Streaming: 163K+ simulated events, one current alert row per vehicle"></a>
  <a href="https://github.com/AlvinDavid225/nyc-taxi-azure-databricks-pipeline"><img src="assets/taxi.svg" width="412" alt="NYC Taxi Pipeline: 38.3M trips, schema mismatch fixed and 88% Manhattan skew salted"></a>
  <a href="https://github.com/AlvinDavid225/azure-databricks-ecommerce-lakehouse"><img src="assets/ecommerce.svg" width="412" alt="E-Commerce Lakehouse: 1.5M+ records modeled into a governed star schema"></a>
</p>

### Look inside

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

## 4 certifications

<p align="center">
  <a href="https://github.com/AlvinDavid225/professional-certifications"><img src="assets/az900.svg" width="202" alt="Microsoft Certified: Azure Fundamentals, AZ-900, October 2022"></a>
  <a href="https://github.com/AlvinDavid225/professional-certifications"><img src="assets/dp900.svg" width="202" alt="Microsoft Certified: Azure Data Fundamentals, DP-900, October 2022"></a>
  <a href="https://github.com/AlvinDavid225/professional-certifications"><img src="assets/ai900.svg" width="202" alt="Microsoft Certified: Azure AI Fundamentals, AI-900, December 2022"></a>
  <a href="https://github.com/AlvinDavid225/professional-certifications"><img src="assets/aws.svg" width="202" alt="AWS Certified Cloud Practitioner, May 2023 to May 2026"></a>
</p>

## Hiring for a data engineering role?

[Email me](mailto:alvindavid225@gmail.com) or [connect on LinkedIn](https://linkedin.com/in/alvindavid225).

<sub>The four builds are independent portfolio projects using public, simulated or demonstration data. MediNexus was implemented in my own Azure subscription and is based on a published reference architecture.</sub>
