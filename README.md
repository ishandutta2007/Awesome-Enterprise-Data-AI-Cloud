# Awesome-Enterprise-Data-AI-Cloud

## Top Enterprise Data & AI Cloud Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Open Lakehouse Architectures, Distributed Compute & SQL Engines, Data Orchestration, MLOps & Model Serving, Data Catalogs & Governance, and Enterprise BI*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data & AI Cloud**. These platforms unify petabyte-scale data engineering, ACID lakehouse table formats, distributed SQL analytics, end-to-end ML/AI lifecycle management, metadata governance, and self-service Business Intelligence—enabling enterprises to build governed data and AI products across multi-cloud and hybrid environments.



**Examples** include Palantir Foundry & AIP, Databricks Data Intelligence Platform, Snowflake AI Data Cloud, C3 AI, Microsoft Fabric, Google Cloud Data & AI (BigQuery & Vertex AI), AWS Data & Analytics (Redshift, EMR & SageMaker), Dataiku, Domo, and Teradata VantageCloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, open lakehouse formats and catalogs (Apache Iceberg, Delta Lake, Apache Polaris, Unity Catalog OSS), distributed compute and MPP SQL engines (Apache Spark, Ray, Trino, StarRocks, ClickHouse), data orchestration and transformation (Apache Airflow, Dagster, dbt Core), MLOps and LLM serving (MLflow, Kubeflow, vLLM), and governance/BI suites (OpenMetadata, Apache Superset) — ideal for data architects, AI/ML platform engineers, data engineers, and CDOs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Data & AI (BigQuery & Vertex AI)](https://google.com)** | Serverless enterprise data warehouse and unified AI platform offering BigQuery Omni multi-cloud analytics, BigLake, and Vertex AI model training, tuning, and agent builder. | BigQuery on-demand: $6.25/TiB scanned (after free tier); Vertex AI: pay-as-you-go token/node-hour pricing | BigQuery Forever Free: 1 TB/month query processing + 10 GB/month active storage; New GCP accounts: $300 credit for 90 days | ~$3.5T–$3.6T market cap (~$402.8B FY25 revenue) |
| **[Microsoft Fabric](https://microsoft.com)** | All-in-one SaaS analytics and AI platform uniting OneLake multi-cloud data storage, Synapse Data Engineering/Warehouse, Real-Time Intelligence, Data Factory, and Power BI. | F2 capacity: ~$260–$265/month (2 Capacity Units, pay-as-you-go; pausable) | 60-day free trial (F4/F64 equivalent capacity + 1 TB OneLake storage; excludes Copilot & Private Link) | ~$3.41T market cap (~$331.8B FY26 revenue) |
| **[AWS Data & Analytics (Redshift, EMR, Glue & SageMaker)](https://amazon.com)** | Comprehensive cloud data and AI ecosystem uniting S3 data lakes, Amazon Redshift, serverless Spark/EMR, Glue data integration, and Amazon SageMaker end-to-end MLOps. | Redshift Provisioned: ~$0.25/hr (Serverless: ~$1.50/hr at 4 RPUs); SageMaker: ~$0.05/hr (`ml.t3.medium`) | Redshift Serverless: $300 credit for 90 days; SageMaker: 2-month free trial (250 hrs/month `ml.t3.medium`) | ~$2.1T–$2.2T market cap (~$716.9B FY25 revenue) |
| **[Palantir Foundry & AIP](https://palantir.com)** | Enterprise data operating system and AI platform binding multi-source data pipelines, semantic Ontologies, operational workflows, and LLM agents with granular role-based security governance. | Enterprise contracts start at tens of thousands of $/£ per server core/year (G-Cloud benchmarks) | AIP Developer Tier: $0 forever with hard caps on compute-seconds, data integration, and API usage; corporate PoC trials up to 3 months | ~$380B–$500B market cap (~$4.48B FY25 revenue; ~$7.3B+ run-rate) |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | Unified cloud lakehouse platform combining Apache Spark, Delta Lake, Photon vectorized compute, Unity Catalog governance, Mosaic AI model training/serving, and AI/BI Genie. | $0.07/DBU (AI/Model Serving), $0.15/DBU (Jobs), $0.22/DBU (SQL), $0.40+/DBU (All-Purpose) + cloud VM | Community Edition: $0 forever (shared micro-cluster, restricted capacity); 14-day free trial with DBU credits (cloud VM costs may apply) | $236B private valuation (~$8B+ revenue run-rate) |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Fully managed cloud data platform offering elastic multi-cluster virtual warehouses, Snowpark Python/Java compute, Cortex AI/LLM functions, Apache Iceberg support, and clean-room data sharing. | Standard Edition: $2.00/credit (on-demand) + storage from ~$23/TB/month | 30-day free trial with $400 in usage credits (no credit card required; account suspends at 30 days or $400) | ~$100B–$105B market cap (~$4.68B FY26 revenue) |
| **[Dataiku](https://dataiku.com)** | Collaborative Everyday AI and data science platform enabling technical and business teams to build visual and code-first data pipelines, AutoML models, and governed LLM workflows. | Commercial/Enterprise editions require custom quote (typically scales by user seats and deployment) | Free Edition: $0 forever (local single-user download); Dataiku Cloud: 14-day free trial (up to 5 users, no credit card) | $3.7B private valuation (>$350M ARR) |
| **[Teradata VantageCloud](https://teradata.com)** | Hybrid and multi-cloud enterprise analytics and data platform delivering high-concurrency MPP SQL workloads, ClearScape Analytics in-database ML, and open table format integration. | VantageCloud Lake: ~$4.80–$6.00/hr; Annual Enterprise plans: ~$4,800–$9,000+/month + $23/TB storage | ClearScape Analytics Experience: $0 forever (~30 GB pre-loaded Vantage sandbox, 70+ demos); 30-day Vantage cloud trial via sales | ~$2.93B market cap (~$1.67B FY26 revenue) |
| **[C3 AI Platform](https://c3.ai)** | Model-driven enterprise AI application development suite providing pre-built industry AI applications, unified data integration, feature stores, and predictive analytics. | C3 Code: $1,000/month (1,000 C3 Credits); GenAI 3-month pilots: ~$250,000; Enterprise: ~$500,000+ | No public free tier or self-service free trial; entry-level developer access starts at $1,000/month (C3 Code) | ~$750M–$800M market cap (~$250.3M FY26 revenue) |
| **[Domo](https://domo.com)** | Cloud-native Business Intelligence and data experience platform combining ETL data connectors, cloud data warehousing, real-time executive dashboards, and embedded analytics. | ~$30,000/year starting consumption credit tier (unlimited user seats) | 30-day free trial with full core platform access (data integration, Magic ETL, BI, AI; no credit card required) | ~$145M–$165M market cap (~$318.9M FY26 revenue) |



## Open-Source GitHub Projects



- **[Apache Iceberg (`apache/iceberg`)](https://github.com)**  

  Flagship open-source high-performance table format for huge analytic datasets bringing ACID transactions, schema/partition evolution, time travel, and multi-engine interoperability to object storage.



- **[Delta Lake (`delta-io/delta`)](https://github.com)**  

  Linux Foundation open-source storage framework providing ACID transactions, scalable metadata handling, and unified batch/streaming data processing on top of Apache Parquet.



- **[Apache Polaris (`apache/polaris`) & Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com)**  

  Open-source, vendor-neutral lakehouse catalogs providing centralized multi-engine governance, RBAC permissions, and Iceberg REST APIs across Spark, Trino, Flink, and DuckDB.



- **[Apache Spark (`apache/spark`)](https://github.com)**  

  Industry-standard open-source unified analytics engine for large-scale distributed data engineering, SQL, structured streaming, and machine learning across Kubernetes and cloud clusters.



- **[Ray (`ray-project/ray`)](https://github.com)**  

  Leading open-source unified compute framework for scaling Python and AI workloads—powering distributed data preprocessing (Ray Data), model training, hyperparameter tuning, and serving.



- **[Trino (`trinodb/trino`)](https://github.com)**  

  High-concurrency distributed MPP SQL query engine engineered for fast interactive analytics across petabyte-scale data lakes and federated relational/NoSQL databases.



- **[StarRocks (`StarRocks/starrocks`) & ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  

  Next-generation open-source vectorized MPP/columnar analytical databases delivering sub-second OLAP queries, real-time ingestion, and lakehouse querying.



- **[Apache Flink (`apache/flink`)](https://github.com)**  

  Premier open-source stateful stream and batch processing engine delivering low-latency, exactly-once real-time data pipelines and streaming analytics.



- **[Apache Airflow (`apache/airflow`)](https://github.com)**  

  Ubiquitous open-source platform for programmatically authoring, scheduling, and monitoring complex enterprise data and ML workflows as Python DAGs.



- **[Dagster (`dagster-io/dagster`)](https://github.com)**  

  Modern, asset-centric open-source data orchestrator designed for building, testing, and observing software-defined data assets, tables, and ML models with built-in data lineage.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source analytics engineering tool enabling teams to transform warehouse and lakehouse data using modular SQL, version control, automated testing, and documentation.



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Leading open-source ELT data integration platform offering 350+ connectors and a low-code Connector Builder to replicate SaaS, API, and database records into cloud data lakes.



- **[MLflow (`mlflow/mlflow`)](https://github.com)**  

  Comprehensive open-source MLOps and GenAI lifecycle platform for experiment tracking, model registry, prompt engineering, evaluation, and standardized model deployment.



- **[Kubeflow (`kubeflow/kubeflow`)](https://github.com)**  

  CNCF open-source Cloud-Native AI/ML platform on Kubernetes providing multi-user notebooks, distributed training operators, hyperparameter tuning (Katib), and KServe model serving.



- **[vLLM (`vllm-project/vllm`)](https://github.com)**  

  High-throughput, memory-efficient open-source LLM and VLM inference serving engine featuring PagedAttention, continuous batching, and OpenAI-compatible APIs.



- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com)**  

  Unified open-source metadata repository and data governance platform providing end-to-end column-level lineage, data discovery, quality profiling, and collaboration.



- **[DataHub (`datahub-project/datahub`)](https://github.com)**  

  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data cataloging, governance, impact analysis, and AI asset discovery.



- **[Apache Superset (`apache/superset`)](https://github.com)**  

  Modern, enterprise-ready open-source Business Intelligence and data exploration platform featuring SQL Lab, semantic layers, RBAC, and rich interactive visualizations.



- **[Metabase (`metabase/metabase`)](https://github.com)**  

  User-friendly open-source BI and self-service analytics platform empowering business teams to ask visual questions, build dashboards, and embed analytics without writing SQL.



- **[Onyx / Danswer (`onyx-dot-app/onyx`) & Wren AI (`Canner/WrenAI`)](https://github.com)**  

  Open-source enterprise AI knowledge assistant and Generative BI (Text-to-SQL) agents connecting unstructured workplace docs and structured data warehouses with permission awareness.



### Additional Strong Open-Source Options



- **[MinIO (`minio/minio`)](https://github.com)** — High-performance, Kubernetes-native open-source S3-compatible object storage serving as the foundational storage layer for private and hybrid data lakes.
