![Awesome Enterprise Data & AI Cloud Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Data & AI Cloud

**Curated List of Enterprise Data & AI Cloud SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Open Lakehouse Architectures, Distributed Compute & SQL Engines, Data Orchestration, MLOps & LLM Serving, Data Catalogs & Governance, and Enterprise BI.*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data & AI Cloud**. These platforms unify petabyte-scale data engineering, ACID lakehouse table formats, distributed SQL analytics, end-to-end ML/AI lifecycle management, metadata governance, and self-service Business Intelligence—enabling enterprises to build governed data and AI products across multi-cloud and hybrid environments.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Data Management (EDM)** market is estimated at **$135.9B–$137.3B in 2026** (up from ~$123B in 2025, ~11–13% CAGR), while the high-growth **AI Data Management** segment is valued at **$44.9B–$46.8B in 2026** (~22–24% CAGR). The sector is **concentrated (oligopolistic) at the hyperscaler and core lakehouse layer**—where AWS, Microsoft, Google, Databricks, and Snowflake capture the majority of enterprise spend—while remaining **moderately fragmented across specialized tooling** such as orchestration, MLOps, LLM serving, and metadata governance.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending):*

- **[LangChain (`langchain-ai/langchain`)](https://github.com/langchain-ai/langchain)** [![GitHub_Stars](https://img.shields.io/github/stars/langchain-ai/langchain?style=social&color=white)](https://github.com/langchain-ai/langchain/stargazers)  
  Leading open-source framework for building context-aware, reasoning LLM applications, enterprise RAG pipelines, and multi-agent workflows.

- **[vLLM (`vllm-project/vllm`)](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  High-throughput, memory-efficient open-source LLM and VLM inference serving engine featuring PagedAttention, continuous batching, and OpenAI-compatible APIs.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Modern, enterprise-ready open-source Business Intelligence and data exploration platform featuring SQL Lab, semantic layers, RBAC, and rich interactive visualizations.

- **[MinIO (`minio/minio`)](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, Kubernetes-native open-source S3-compatible object storage serving as the foundational storage layer for private and hybrid data lakes.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source columnar OLAP database management system built for real-time analytical queries, observability, and petabyte-scale aggregations.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and self-service analytics platform empowering business teams to ask visual questions, build dashboards, and embed analytics without writing SQL.

- **[Apache Airflow (`apache/airflow`)](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Ubiquitous open-source platform for programmatically authoring, scheduling, and monitoring complex enterprise data and ML workflows as Python DAGs.

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Industry-standard open-source unified analytics engine for large-scale distributed data engineering, SQL, structured streaming, and machine learning across Kubernetes and cloud clusters.

- **[Ray (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Leading open-source unified compute framework for scaling Python and AI workloads—powering distributed data preprocessing (Ray Data), model training, hyperparameter tuning, and serving.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process, high-performance analytical SQL database engine with native Parquet, Iceberg, and Delta Lake support for fast local and serverless lakehouse analytics.

- **[Qdrant (`qdrant/qdrant`)](https://github.com/qdrant/qdrant)** [![GitHub_Stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  High-performance open-source vector database and similarity search engine built in Rust for enterprise RAG, semantic search, and multimodal AI.

- **[Onyx / Danswer (`onyx-dot-app/onyx`)](https://github.com/onyx-dot-app/onyx)** [![GitHub_Stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  Open-source enterprise AI knowledge assistant connecting unstructured workplace documents and apps with permission-aware RAG.

- **[MLflow (`mlflow/mlflow`)](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Comprehensive open-source MLOps and GenAI lifecycle platform for experiment tracking, model registry, prompt engineering, evaluation, and standardized model deployment.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Premier open-source stateful stream and batch processing engine delivering low-latency, exactly-once real-time data pipelines and streaming analytics.

- **[Prefect (`PrefectHQ/prefect`)](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Modern Python-native workflow orchestration platform for turning data and AI scripts into resilient, observable, event-driven pipelines.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source ELT data integration platform offering 350+ connectors and a low-code Connector Builder to replicate SaaS, API, and database records into cloud data lakes.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  Open-source Generative BI (Text-to-SQL) agent connecting structured data warehouses and semantic models to natural language analytics.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Modern, asset-centric open-source data orchestrator designed for building, testing, and observing software-defined data assets, tables, and ML models with built-in data lineage.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  High-performance, real-time MPP analytical database based on columnar storage, delivering sub-second queries for lakehouse analytics and BI.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata repository and data governance platform providing end-to-end column-level lineage, data discovery, quality profiling, and collaboration.

- **[Kubeflow (`kubeflow/kubeflow`)](https://github.com/kubeflow/kubeflow)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/kubeflow?style=social&color=white)](https://github.com/kubeflow/kubeflow/stargazers)  
  CNCF open-source Cloud-Native AI/ML platform on Kubernetes providing multi-user notebooks, distributed training operators, hyperparameter tuning (Katib), and KServe model serving.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source analytics engineering tool enabling teams to transform warehouse and lakehouse data using modular SQL, version control, automated testing, and documentation.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  High-concurrency distributed MPP SQL query engine engineered for fast interactive analytics across petabyte-scale data lakes and federated relational/NoSQL databases.

- **[DataHub (`datahub-project/datahub`)](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data cataloging, governance, impact analysis, and AI asset discovery.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation open-source vectorized MPP analytical database delivering sub-second OLAP queries, real-time ingestion, and open lakehouse querying.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Open-source data quality and validation framework enabling teams to profile, test, and document data pipelines across warehouses and lakes.

- **[Apache Iceberg (`apache/iceberg`)](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Flagship open-source high-performance table format for huge analytic datasets bringing ACID transactions, schema/partition evolution, time travel, and multi-engine interoperability to object storage.

- **[Delta Lake (`delta-io/delta`)](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Linux Foundation open-source storage framework providing ACID transactions, scalable metadata handling, and unified batch/streaming data processing on top of Apache Parquet.

- **[Feast (`feast-dev/feast`)](https://github.com/feast-dev/feast)** [![GitHub_Stars](https://img.shields.io/github/stars/feast-dev/feast?style=social&color=white)](https://github.com/feast-dev/feast/stargazers)  
  Open-source feature store for machine learning that manages and serves consistent features for both offline training and low-latency online inference.

- **[Apache Hudi (`apache/hudi`)](https://github.com/apache/hudi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Open-source transactional data lake platform bringing stream processing, record-level upserts/deletes, and incremental pipelines to cloud object storage.

- **[Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open-source universal catalog for data and AI assets providing unified governance, access control, and multimodal interoperability across lakehouse engines.

- **[Apache Polaris (`apache/polaris`)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Open-source, vendor-neutral Iceberg REST catalog providing centralized multi-engine governance and RBAC permissions across Spark, Trino, Flink, and DuckDB.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Data-AI-Cloud&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Data-AI-Cloud&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Data & AI Cloud**! 🙌  
If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute your favorite Enterprise Data & AI tools
- 📢 **Share** it with your data engineering, MLOps, and AI architecture teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates!

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Data-AI-Cloud&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Data-AI-Cloud_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Data-AI-Cloud_growth.svg">
  </picture>
</a>
