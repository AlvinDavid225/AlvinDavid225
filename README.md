# Hi, I'm Alvin David 👋

### Azure Databricks Data Engineer

I'm a **Data Engineer** with **3 years of production ETL experience** at Cognizant and hands-on expertise in **Azure Databricks, PySpark, Delta Lake, Unity Catalog, Structured Streaming and Azure Data Factory**.

I build **batch and real-time data pipelines** using **Medallion Architecture**, tune Spark workloads, and deliver clean, analytics-ready tables.

📫 [LinkedIn](https://linkedin.com/in/alvindavid225) · [alvindavid225@gmail.com](mailto:alvindavid225@gmail.com)

---

## 🛠 Technical Skills

| Area | Skills |
|---|---|
| **Big Data** | Azure Databricks, Apache Spark, PySpark, Structured Streaming, Databricks Workflows |
| **Lakehouse** | Delta Lake, Medallion Architecture, Unity Catalog, MERGE, OPTIMIZE, Z-ORDER |
| **Azure** | Azure Data Factory, ADLS Gen2, Event Hubs, Azure SQL Database, Key Vault |
| **Languages** | Python, Advanced SQL |
| **Data Engineering** | ETL / ELT, Data Modeling, Star Schema, Incremental Loading, Data Quality, Spark Optimization |
| **Other** | AWS S3, Amazon Redshift, Power BI, Git |

---

## 🚀 Featured Projects

### ⚡ [Fleet Telemetry Real-Time Streaming Platform](https://github.com/AlvinDavid225/azure-databricks-real-time-streaming)

`Azure Databricks` `PySpark` `Structured Streaming` `Event Hubs (Kafka)` `Delta Lake` `Unity Catalog`

Real-time fleet monitoring platform that processed **163,000+ simulated telemetry events** through three concurrent streams.

- **Medallion streaming:** Bronze → Silver → Gold, with checkpointing and watermarking
- **Real-time aggregation:** one-minute tumbling windows and stream-static joins
- **No duplicate alerts:** `foreachBatch` + Delta `MERGE` keeps one current alert per vehicle
- **Reporting:** live operations dashboard in Databricks AI/BI

### 🏗️ [Azure Databricks E-Commerce Lakehouse](https://github.com/AlvinDavid225/azure-databricks-ecommerce-lakehouse)

`Azure Databricks` `PySpark` `Delta Lake` `Unity Catalog` `Databricks Workflows` `AI/BI`

End-to-end lakehouse that turns 9 raw CSV files, **1.5M+ records**, into a governed star schema.

- **Medallion Architecture:** raw, cleaned and business-ready Delta tables
- **Safe reruns:** idempotent Delta `MERGE` loads for orders and payments
- **Data modeling:** star schema with one fact table and four dimensions
- **Performance:** `OPTIMIZE` + `Z-ORDER` on the fact table
- **Governance and scheduling:** Unity Catalog lineage and a daily Databricks Workflow

### 🚕 [NYC Yellow Taxi Data Pipeline](https://github.com/AlvinDavid225/nyc-taxi-azure-databricks-pipeline)

`Azure Databricks` `PySpark` `Delta Lake` `ADLS Gen2` `Azure Key Vault` `Power BI`

Large-scale batch pipeline processing **38.3 million taxi trips**.

- **Schema mismatch solved:** recovered 92% of rows that had landed in rescued data
- **Data skew solved:** four-bucket salting for Manhattan, which held 88% of trips
- **Less shuffling:** broadcast join with a 265-row lookup table
- **Data quality:** eight rules removed 2.7M invalid rows
- **Secure access:** Azure Key Vault + OAuth 2.0

### 🏥 [MediNexus Healthcare Data Platform](https://github.com/AlvinDavid225/medinexus-azure-data-platform)

`Azure Data Factory` `Azure Databricks` `PySpark` `Delta Lake` `Unity Catalog` `Azure SQL` `Logic Apps`

Metadata-driven platform that loads PostgreSQL tables and partner CSV files into a healthcare lakehouse.

- **One reusable framework:** Azure SQL control tables tell ADF what to load and how
- **Three load types:** full, append and `MERGE`, with watermark-based incremental loading
- **Medallion Architecture:** parameterized PySpark notebooks from Bronze to Gold
- **Monitoring:** audit log for every table, plus an email summary after each run
- **Analytics:** Databricks dashboards and Genie on the Gold tables

Code: [ADF pipelines](https://github.com/AlvinDavid225/medinexus-azure-data-factory) · [Databricks notebooks](https://github.com/AlvinDavid225/medinexus-adb-repo)

### 🔄 [Azure Data Factory Real-World Scenarios](https://github.com/AlvinDavid225/ADF-Real-World-Scenarios)

`Azure Data Factory` `ADLS Gen2` `Azure SQL`

Guide to **11 pipeline patterns**, including metadata-driven loads, watermarking, event triggers, parameterization and error logging.

---

## 💼 Production Experience

**Cognizant · 3 years**

- Developed and supported **20+ production ETL pipelines** using SQL, AWS S3, REST APIs and Amazon Redshift
- Built a metadata-driven ingestion framework for **25 vendor and brand feeds**, with automated quality checks, retries and alerts

---

## 📜 Certifications

- **AZ-900:** Microsoft Certified: Azure Fundamentals
- **DP-900:** Microsoft Certified: Azure Data Fundamentals
- **AI-900:** Microsoft Certified: Azure AI Fundamentals
- **AWS Certified Cloud Practitioner** (2023 to 2026)

[View certificates](https://github.com/AlvinDavid225/professional-certifications)

---

<sub>Featured projects are independent portfolio work using public, simulated or demonstration data. MediNexus was implemented in my own Azure subscription and is based on a published reference architecture.</sub>
