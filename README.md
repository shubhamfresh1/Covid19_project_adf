# 🦠 COVID-19 Data Engineering Project using Azure Data Factory

## 📌 Project Overview

This project demonstrates an end-to-end **COVID-19 data engineering and ETL pipeline using Microsoft Azure Data Factory (ADF)**.

The solution ingests COVID-19 and population-related datasets from external sources, processes and transforms the data using Azure Data Factory, and prepares structured datasets for downstream SQL-based analysis.

The project demonstrates practical Azure Data Engineering concepts including:

* Azure Data Factory
* ETL / ELT pipelines
* Azure Data Flows
* Parameterized data pipelines
* HTTP data ingestion
* Azure Blob Storage / Azure Data Lake Storage
* SQL data processing
* Dataset and Linked Service configuration
* Data transformation
* Data orchestration
* Pipeline automation
* Incremental / multi-stage processing

---

## 🎯 Project Objectives

The main objectives of this project are to:

1. Ingest COVID-19 data from external sources.
2. Ingest population reference data.
3. Store raw data in Azure storage.
4. Process and transform the raw datasets using Azure Data Factory.
5. Create structured datasets for downstream analysis.
6. Implement reusable ADF pipelines and data flows.
7. Prepare processed data for SQL-based analytics.

---

# 🏗️ Architecture

```text
                 EXTERNAL DATA SOURCES
                         │
             ┌───────────┴───────────┐
             │                       │
             ▼                       ▼
       COVID-19 Data           Population Data
             │                       │
             ▼                       ▼
        HTTP Source             HTTP / File Source
             │                       │
             └───────────┬───────────┘
                         ▼
                AZURE DATA FACTORY
                         │
             ┌───────────┴───────────┐
             │                       │
             ▼                       ▼
       Ingestion Pipelines      Data Flows
             │                       │
             ▼                       ▼
        Raw Storage          Transformation
             │                       │
             └───────────┬───────────┘
                         ▼
                  Processed Data
                         │
                         ▼
                  SQL Processing
                         │
                         ▼
                    Analytics
```

---

# 🛠️ Technologies Used

| Technology              | Purpose                                          |
| ----------------------- | ------------------------------------------------ |
| Microsoft Azure         | Cloud platform                                   |
| Azure Data Factory      | Data ingestion, orchestration and transformation |
| Azure Data Flows        | Visual data transformation                       |
| Azure Blob Storage      | Cloud data storage                               |
| Azure Data Lake Storage | Data storage / processing layer                  |
| HTTP                    | External data ingestion                          |
| SQL                     | Structured data processing and analysis          |
| GitHub                  | Source control and project documentation         |

---

# 📥 Data Sources

The project works with COVID-19 datasets and population-related reference data.

The repository contains ADF datasets configured for sources including:

* ECDC COVID-19 data
* Population data
* Country lookup/reference data
* COVID-19 cases and deaths
* Hospital admission data
* Testing-related data

---

# 🔄 ETL Workflow

## 1. Data Ingestion

External COVID-19 data is ingested into Azure storage using Azure Data Factory.

```text
External Source
      ↓
Azure Data Factory
      ↓
Raw Storage
```

The project includes ingestion pipelines for COVID-19 files and population data.

---

## 2. Data Processing

After ingestion, Azure Data Factory Data Flows are used to transform the raw data.

Current Data Flow components include processing for:

* COVID-19 cases and deaths
* Hospital admission data

---

## 3. Data Transformation

The transformation layer prepares the raw data for downstream analysis.

Typical processing includes:

* Selecting required columns
* Data type conversion
* Data cleansing
* Filtering
* Derived columns
* Joining datasets
* Structuring analytical data

---

## 4. SQLization

Processed datasets are prepared for SQL-based consumption.

The project contains dedicated pipelines for SQLizing:

* Cases and deaths
* Hospital admissions
* Testing data

---

# 🔄 Azure Data Factory Pipelines

The repository contains multiple ADF pipelines organized around ingestion, processing and SQLization.

### Data Ingestion

```text
pl_ingest_ecdc_files_data
pl_ingest_population_data
```

These pipelines handle ingestion of external COVID-19 and population datasets.

### Data Processing

```text
pl_process_cases_and_deaths
pl_process_hospital_admission
```

These pipelines process and transform the ingested datasets.

### SQL Processing

```text
pl_sqlize_cases_and_deaths
pl_sqlize_hospital_admission_daily
pl_sqlize_testing
```

These pipelines prepare processed data for SQL-based consumption.

### Pipeline Orchestration

```text
pl_execute_ecdc_all_data
```

This pipeline is used to coordinate execution across the data-processing workflow.

---

# 🔀 Azure Data Flows

The project includes Azure Data Factory Mapping Data Flows for transformation.

### Hospital Admissions

```text
df_Hospital_admission
```

Used to process hospital admission data.

### Cases and Deaths

```text
df_cases_and_deaths
```

Used to transform COVID-19 cases and deaths data.

---

# 📂 Dataset Layer

The project contains ADF datasets representing different data sources and processing stages.

Examples include:

```text
Ds_dimdate
df_cases_and_deaths_ds
ds_country_lookup
ds_ecdc_all_files_csv_http
ds_ecdc_all_files_list
ds_ecdc_all_files_raw_csv_dl
ds_population_raw_gz
ds_poputlation_raw_tsv
ds_processed_Cases_and_Deaths
```

These datasets provide the metadata and source/sink definitions required by the ADF pipelines.

---

# 🔗 Linked Services

The project uses multiple Azure Data Factory Linked Services for connecting to different systems.

Examples include:

```text
ls_ablob_covidreportingsa
ls_adls_covidreportingdl
ls_http_opendata_ecdc_europa_eu
ls_sql_CovidDB
```

These connections support:

* External HTTP sources
* Azure Blob Storage
* Azure Data Lake Storage
* SQL database connectivity

---

# 🗃️ Data Processing Layers

The project follows a multi-stage ETL approach:

```text
             RAW DATA
                 │
                 ▼
        ┌─────────────────┐
        │  Azure Storage  │
        └─────────────────┘
                 │
                 ▼
        ┌─────────────────┐
        │   Data Flows    │
        │ Transformation  │
        └─────────────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Processed Data  │
        └─────────────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ SQL Processing  │
        └─────────────────┘
                 │
                 ▼
              ANALYTICS
```

---

# 📊 Business Use Cases

The processed data can be used to analyze:

* COVID-19 case trends
* Death trends
* Hospital admissions
* Testing activity
* Population-adjusted COVID metrics
* Country-level comparisons
* Daily COVID-19 statistics

---

# 📁 Repository Structure

```text
Covid19_project_adf/
│
├── dataflow/
│   ├── df_Hospital_admission.json
│   └── df_cases_and_deaths.json
│
├── dataset/
│   ├── Ds_dimdate.json
│   ├── df_cases_and_deaths_ds.json
│   ├── ds_country_lookup.json
│   ├── ds_ecdc_all_files_csv_http.json
│   ├── ds_ecdc_all_files_list.json
│   ├── ds_ecdc_all_files_raw_csv_dl.json
│   ├── ds_population_raw_gz.json
│   ├── ds_poputlation_raw_tsv.json
│   └── ds_processed_Cases_and_Deaths.json
│
├── linkedService/
│   ├── ls_ablob_covidreportingsa.json
│   ├── ls_adls_covidreportingdl.json
│   ├── ls_http_opendata_ecdc_europa_eu.json
│   └── ls_sql_CovidDB.json
│
├── pipeline/
│   ├── pl_execute_ecdc_all_data.json
│   ├── pl_ingest_ecdc_files_data.json
│   ├── pl_ingest_population_data.json
│   ├── pl_process_cases_and_deaths.json
│   ├── pl_process_hospital_admission.json
│   ├── pl_sqlize_cases_and_deaths.json
│   ├── pl_sqlize_hospital_admission_daily.json
│   └── pl_sqlize_testing.json
│
├── trigger/
│
├── factory/
│
├── covid19 Project ADF/
│
└── publish_config.json
```

---

# 🔐 Security

This repository contains Azure Data Factory configuration files.

**Never commit:**

* Azure access keys
* Storage account keys
* Passwords
* Client secrets
* SAS tokens
* Connection strings containing credentials
* Authentication tokens

Sensitive configuration should be stored securely outside source control.

---

# 🚀 How to Reproduce

To reproduce this project, you need:

* An Azure subscription
* Azure Data Factory
* Azure Storage / ADLS Gen2
* SQL database
* Access to the required external COVID-19 data sources

### High-Level Setup

1. Create the required Azure storage resources.
2. Create an Azure Data Factory instance.
3. Configure the required Linked Services.
4. Configure datasets.
5. Import/configure the Data Flows.
6. Configure the ingestion pipelines.
7. Configure processing pipelines.
8. Configure SQLization pipelines.
9. Configure triggers where required.
10. Execute the orchestration pipeline.
11. Validate the processed data.

---

# 🧠 Data Engineering Concepts Demonstrated

This project demonstrates practical experience with:

* Azure Data Factory
* ETL pipelines
* Data ingestion
* Data orchestration
* Mapping Data Flows
* Data transformation
* Cloud storage
* ADLS Gen2
* Azure Blob Storage
* HTTP data sources
* SQL integration
* Pipeline dependencies
* Dataset configuration
* Linked Services
* Data processing
* Data quality and transformation workflows

---

# 🔮 Future Improvements

Potential improvements include:

* Add incremental loading
* Add parameterized pipelines
* Add automated data-quality checks
* Add pipeline monitoring
* Add retry and failure handling
* Add CI/CD using GitHub Actions or Azure DevOps
* Add Power BI dashboard
* Add Azure Databricks for large-scale transformations
* Implement a Bronze-Silver-Gold architecture
* Add metadata-driven ingestion

---

# 👨‍💻 Author

**Shubham Jamdhade**

Data Engineer

### Core Skills

`Python` `SQL` `PySpark` `Azure Data Factory` `Azure Databricks` `ADLS Gen2` `Delta Lake` `Azure Synapse Analytics`

---

⭐ If you find this project useful, feel free to star the repository.
