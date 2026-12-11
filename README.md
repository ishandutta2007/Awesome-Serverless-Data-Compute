# Awesome-Serverless-Data-Compute

# Top Serverless Data Compute Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Scale-to-Zero Data Engines, Function-as-a-Service (FaaS), Edge V8/Wasm Isolates, Serverless SQL & Lakehouse Compute, and Elastic GPU/Data Runtimes*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Serverless Data Compute**. These systems decouple stateless compute from durable storage—enabling scale-to-zero execution, sub-second cold starts, elastic data transformations, edge SQL/JS/Wasm workers, and on-demand CPU/GPU data pipelines without manual cluster provisioning.

**Examples** include Palantir Serverless Compute, Databricks Serverless, Snowflake, AWS Lambda, Modal, Google Cloud Run, Cloudflare Workers, Vercel, Neon, and MotherDuck (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Kubernetes scale-to-zero FaaS platforms, edge V8/WebAssembly workers, disaggregated serverless databases, single-node vectorized data engines (DuckDB/Polars/DataFusion), and elastic distributed compute — ideal for data engineers, cloud architects, AI/ML infrastructure teams, and full-stack edge developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry (Serverless Compute & Transforms)](https://palantir.com)**  
  Cloud data and AI platform providing elastic, auto-scaling Python/SQL data transformation compute and on-demand Ontology function execution without cluster management.

- **[Databricks Serverless Compute](https://databricks.com)**  
  Instant-on, elastic lakehouse compute powering Serverless SQL Warehouses, Serverless Notebooks, and Serverless Workflows accelerated by Photon.

- **[Snowflake](https://snowflake.com)**  
  Cloud Data Platform built around disaggregated multi-cluster virtual warehouses that spin up in seconds, auto-suspend when idle, and run Snowpark Python/SQL workloads.

- **[AWS Lambda](https://amazon.com)**  
  Industry-standard serverless event-driven compute service executing lightweight ETL, stream processing (Kinesis/Kafka/SQS), and DuckDB/Polars data pipelines on demand.

- **[Modal](https://modal.com)**  
  Serverless cloud compute platform built for AI and data engineers, enabling sub-second container cold starts and instant scaling across thousands of CPUs and GPUs in pure Python.

- **[Google Cloud Run](https://google.com)**  
  Fully managed serverless container platform running stateless HTTP services, event workers, and batch data jobs with scale-to-zero concurrency.

- **[Cloudflare Workers](https://cloudflare.com)**  
  Globally distributed edge compute platform powered by V8 isolates with zero cold starts, integrating directly with D1 SQLite, R2 object storage, and Queues.

- **[Vercel (Fluid Compute & Edge Functions)](https://vercel.com)**  
  Serverless frontend and edge compute cloud offering active CPU concurrency scaling, edge middleware, and direct integrations with Neon and Upstash.

- **[Neon](https://neon.tech)**  
  Serverless PostgreSQL platform featuring separated storage and compute, scale-to-zero suspension, instant copy-on-write branching, and HTTP/WebSocket drivers.

- **[MotherDuck](https://motherduck.com)**  
  Serverless cloud analytics platform powered by DuckDB enabling hybrid local-and-cloud SQL execution, instant elasticity, and zero-ops Parquet querying.

## Open-Source GitHub Projects

- **[Knative (Serving & Eventing)](https://github.com)**  
  CNCF incubating Kubernetes-based platform for building, deploying, and managing modern serverless, scale-to-zero container workloads and event-driven pipelines.

- **[OpenFaaS](https://github.com)**  
  Popular open-source serverless functions framework making it simple to package Python/Go/Node data handlers and ML models into auto-scaling Docker/Kubernetes containers.

- **[KEDA (Kubernetes Event-driven Autoscaling)](https://github.com)**  
  CNCF graduated event-driven autoscaler enabling any Kubernetes deployment or data worker to scale down to zero based on Kafka lag, SQS queues, Prometheus metrics, or cron schedules.

- **[OpenWhisk (Apache OpenWhisk)](https://github.com)**  
  Distributed, event-driven open-source serverless compute platform executing functions in response to incoming events at any scale.

- **[Fission](https://github.com)**  
  Fast, open-source serverless functions framework for Kubernetes featuring warm container pools for sub-100ms cold starts across Python, Node.js, Go, and Java.

- **[Nuclio](https://github.com)**  
  High-performance open-source serverless framework engineered specifically for real-time data science, streaming ingestion, and GPU-accelerated ML workloads.

- **[Cloudflare workerd](https://github.com)**  
  The official open-source JavaScript/WebAssembly runtime powering Cloudflare Workers, enabling self-hosted V8-isolate edge compute anywhere.

- **[Spin (Fermyon)](https://github.com)**  
  Open-source developer framework for building and running ultra-fast, microservice-style WebAssembly (Wasm) serverless applications with sub-millisecond startup.

- **[wasmCloud](https://github.com)**  
  CNCF open-source distributed WebAssembly application runtime providing portable, capability-driven serverless compute across clouds and edge devices.

- **[Firecracker](https://github.com)**  
  AWS's open-source virtualization technology powering AWS Lambda and Fargate, launching secure, lightweight microVMs in milliseconds for multi-tenant serverless compute.

- **[Kata Containers](https://github.com)**  
  Open-source container runtime utilizing lightweight hardware-isolated microVMs to deliver strong tenant isolation for serverless container platforms.

- **[DuckDB](https://github.com)**  
  In-process analytical SQL engine widely embedded inside serverless functions (Lambda, Cloud Run, Workers) to query Parquet, CSV, and Iceberg data without external servers.

- **[Polars](https://github.com)**  
  Blazing-fast, multi-threaded DataFrame library written in Rust on Apache Arrow—ideal for memory-efficient serverless ETL jobs without heavy JVM overhead.

- **[Apache DataFusion](https://github.com)**  
  Extensible open-source query execution framework written in Rust using Apache Arrow, serving as the core compute engine for modern serverless SQL and Lakehouse systems.

- **[Neon (`neondatabase/neon`)](https://github.com)**  
  Open-source serverless PostgreSQL architecture separating stateless Postgres compute nodes from a distributed Rust Pageserver and Safekeeper WAL storage engine.

- **[libSQL & Sqld (Turso)](https://github.com)**  
  Open-source fork of SQLite engineered for serverless and edge compute with HTTP/WebSocket transport and embedded read replicas.

- **[Ray (`ray-project/ray`)](https://github.com)**  
  Unified open-source distributed compute framework powering elastic Python data processing (Ray Data), distributed ML, and auto-scaling Kubernetes clusters (KubeRay).

- **[Dask (`dask/dask`)](https://github.com)**  
  Flexible open-source Python parallel computing library scaling Pandas and NumPy data pipelines dynamically across elastic cloud workers.

- **[Apache Spark (with Kubernetes Operator & Celeborn)](https://github.com)**  
  Elastic Kubernetes Spark execution paired with remote shuffle services to enable ephemeral, disaggregated batch and streaming data compute.

- **[StarRocks / Apache Doris (Shared-Data Compute Nodes)](https://github.com)**  
  Cloud-native MPP analytical databases supporting separation of stateless Compute Nodes (CN) from S3 object storage for elastic query scaling.

### Additional Strong Open-Source Options

- **[dlt (data load tool)](https://github.com)** for a lightweight Python library purpose-built to run incremental data ingestion pipelines inside serverless functions and GitHub Actions.
- **[Benthos / Redpanda Connect](https://github.com)** for a stateless, low-footprint stream processor ideal for serverless container event transformations.
- **[Litestream](https://github.com)** for streaming SQLite WAL replication to S3 object storage, giving stateless serverless containers durable relational state.
- **[Karpenter](https://github.com)** for just-in-time Kubernetes node provisioning that rapidly spins up right-sized CPU/GPU instances for bursty data workloads.
- **[Temporal](https://github.com)** for durable execution orchestration coordinating long-running, fault-tolerant workflows across ephemeral serverless functions.

**Frameworks for building custom systems**: Combine **Knative** or **KEDA + OpenFaaS** (scale-to-zero Kubernetes compute), **Firecracker** (secure microVM isolation), **DuckDB + Polars + dlt** (fast, low-memory serverless ETL & SQL processing), **Neon** or **libSQL** (disaggregated serverless database state), and **Temporal** (durable workflow orchestration) for a complete open-source Serverless Data Compute stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
