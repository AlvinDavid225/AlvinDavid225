# Hi, I'm Alvin David 👋

## Data Engineer

I'm a **Data Engineer** with **3 years of production data engineering experience** at Cognizant and hands-on expertise in **Azure Databricks, PySpark, Delta Lake, Unity Catalog, Structured Streaming and Azure Data Factory**.

I work across **batch and real-time pipelines, ETL / ELT, data modeling, data warehousing, lakehouse design, data quality and SQL optimization**.

📫 [LinkedIn](https://linkedin.com/in/alvindavid225) · [alvindavid225@gmail.com](mailto:alvindavid225@gmail.com)

---

# 🚀 Featured Projects

## 🏥 [MediNexus: Metadata-Driven Healthcare Data Platform](https://github.com/AlvinDavid225/medinexus-azure-data-platform)

`Azure Data Factory` `Azure Databricks` `PySpark` `Delta Lake` `Unity Catalog` `Azure SQL` `PostgreSQL`

**❗ Problem:** Hospital data sits in PostgreSQL tables and partner CSV files, and each dataset needs a different load.

**✅ Solution:** One metadata-driven pipeline that reads control tables and loads every dataset the right way.

- **Metadata-driven ADF:** Azure SQL control tables decide what to load and how
- **Full, append and MERGE loads:** watermarks handle incremental data
- **Medallion Architecture:** reusable PySpark notebooks from Bronze to Gold
- **Governance and security:** Unity Catalog, Key Vault and managed identity
- **Monitoring:** audit log for every table and an email summary after each run
- **CI/CD setup:** ADF and Databricks connected to GitHub, with ADF deployment templates published to `adf_publish`

**Code:** [ADF pipelines](https://github.com/AlvinDavid225/medinexus-azure-data-factory) · [Databricks notebooks](https://github.com/AlvinDavid225/medinexus-adb-repo)

## ⚡ [Fleet Telemetry Real-Time Streaming Platform](https://github.com/AlvinDavid225/azure-databricks-real-time-streaming)

`Azure Databricks` `PySpark` `Structured Streaming` `Event Hubs` `Delta Lake` `Unity Catalog`

**❗ Problem:** Fleet teams need to see speeding, low fuel and engine faults while vehicles are still on the road.

**✅ Solution:** A streaming pipeline that processed **163,000+ simulated events** and shows the latest alert for each vehicle.

- **Medallion Architecture:** Bronze, Silver and Gold streams running together
- **Real-time aggregation:** one-minute windows, watermarking and stream-static joins
- **No duplicate alerts:** `foreachBatch` with Delta **MERGE**
- **Reporting:** live operations dashboard in Databricks AI/BI

## 🏗️ [Azure Databricks E-Commerce Lakehouse](https://github.com/AlvinDavid225/azure-databricks-ecommerce-lakehouse)

`Azure Databricks` `PySpark` `Delta Lake` `Unity Catalog` `Databricks Workflows` `AI/BI`

**❗ Problem:** Sales data is spread across 9 raw CSV files with nulls, invalid values and no single source of truth.

**✅ Solution:** A governed lakehouse that turns **1.5M+ records** into one trusted star schema.

- **Medallion Architecture:** raw, cleaned and business-ready Delta tables
- **Data modeling:** star schema with one fact table and four dimensions
- **Safe reruns:** idempotent Delta **MERGE** loads
- **Performance:** **OPTIMIZE** and **Z-ORDER** on the fact table
- **Automation:** daily Databricks Workflow with Unity Catalog lineage

## 🚕 [NYC Yellow Taxi Data Pipeline](https://github.com/AlvinDavid225/nyc-taxi-azure-databricks-pipeline)

`Azure Databricks` `PySpark` `Delta Lake` `ADLS Gen2` `Azure Key Vault` `Power BI`

**❗ Problem:** A data type mismatch pushed 92% of rows into rescued data, and Manhattan alone held 88% of trips.

**✅ Solution:** A batch pipeline that recovered those rows and balanced the skew across **38.3 million trips**.

- **Medallion Architecture:** Bronze to Gold, with KPI tables for Power BI
- **Schema fix:** each file read separately with explicit data types
- **Spark optimization:** four-bucket **salting**, **broadcast join** and **Z-ORDER**
- **Data quality:** eight rules removed 2.7M invalid rows

## 🔄 [Azure Data Factory Real-World Scenarios](https://github.com/AlvinDavid225/ADF-Real-World-Scenarios)

`Azure Data Factory` `ADLS Gen2` `Azure SQL`

Guide to **11 pipeline patterns**, including dynamic loads, watermarking, event triggers and error logging.

---

# 🛠 Technical Skills

| Area | Skills |
|---|---|
| **Big Data** | Azure Databricks, Apache Spark, PySpark, Structured Streaming, Databricks Workflows |
| **Lakehouse** | Delta Lake, Medallion Architecture, Unity Catalog, MERGE, OPTIMIZE, Z-ORDER |
| **Azure** | Azure Data Factory, ADLS Gen2, Event Hubs, Azure SQL Database, Key Vault |
| **Languages** | Python, Advanced SQL |
| **Data Engineering** | ETL / ELT, Incremental Loading, Data Quality, Spark Optimization |
| **Data Warehousing** | Amazon Redshift, Data Modeling, Star Schema, Fact and Dimension Tables |
| **Other** | AWS S3, REST APIs, Power BI, Git, GitHub |

---

# 💼 Production Experience

**Cognizant · 3 years**

- Developed and supported **20+ production data pipelines** using SQL, AWS S3, REST APIs and Amazon Redshift
- Built a **metadata-driven ingestion framework** for **25 vendor and brand feeds**, with automated quality checks, retries and alerts
- Designed **Redshift fact and dimension tables** for reporting

---

# 📜 Certifications

- **AZ-900:** Microsoft Certified: Azure Fundamentals
- **DP-900:** Microsoft Certified: Azure Data Fundamentals
- **AI-900:** Microsoft Certified: Azure AI Fundamentals
- **AWS Certified Cloud Practitioner** (2023 to 2026)

[View certificates](https://github.com/AlvinDavid225/professional-certifications)

---

<sub>Featured projects are independent portfolio work using public, simulated or demonstration data. MediNexus was implemented in my own Azure subscription and is based on a published reference architecture.</sub>
