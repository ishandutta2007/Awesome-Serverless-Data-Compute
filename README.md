# Awesome-Serverless-Data-Compute 🚀

![Banner](assets/banner.svg)

## Top Serverless Data Compute Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Serverless-Data-Compute?style=flat-square&logo=github&color=yellow" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Serverless-Data-Compute?style=flat-square&logo=github&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Serverless-Data-Compute?style=flat-square&color=green" alt="License" />
  <img src="https://img.shields.io/badge/Last%20Updated-December%202026-brightgreen?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  

*Focused on Scale-to-Zero Data Engines, Function-as-a-Service (FaaS), Edge V8/Wasm Isolates, Serverless SQL & Lakehouse Compute, and Elastic GPU/Data Runtimes*  

**Last updated: December 2026**

---

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Serverless Data Compute**. These systems decouple stateless compute from durable storage—enabling scale-to-zero execution, sub-second cold starts, elastic data transformations, edge SQL/JS/Wasm workers, and on-demand CPU/GPU data pipelines without manual cluster provisioning.

**Examples** include Palantir Serverless Compute, Databricks Serverless, Snowflake, AWS Lambda, Modal, Google Cloud Run, Cloudflare Workers, Vercel, Neon, and MotherDuck (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Kubernetes scale-to-zero FaaS platforms, edge V8/WebAssembly workers, disaggregated serverless databases, single-node vectorized data engines (DuckDB/Polars/DataFusion), and elastic distributed compute — ideal for data engineers, cloud architects, AI/ML infrastructure teams, and full-stack edge developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)
- [Support](#support)

---

## Sector Overview & Market Dynamics 📊

The **Serverless Data Compute** market is estimated at **$15–25B ARR (2024)** spanning FaaS, serverless databases, lakehouse compute, and edge runtimes, growing at **25–35% CAGR**. The sector is **moderately concentrated** at the infrastructure layer (AWS Lambda, Snowflake, Databricks dominate enterprise spend) but **highly fragmented** at the edge/Wasm and open-source layers where Cloudflare, Vercel, and a long tail of CNCF projects (Knative, KEDA, Spin, wasmCloud) compete vigorously—no single winner-take-all dynamic has emerged across all sub-categories.

---

## SaaS/Hosted Platforms ☁️

| Rank | Platform | Pricing (Starting Tier) | Free Tier Limits | Company Size (Valuation/Revenue) | Description |
|------|----------|------------------------|------------------|----------------------------------|-------------|
| 1 | **[AWS Lambda](https://aws.amazon.com/lambda/)** | $0.20 per 1M requests + $0.0000166667 per GB-second | 1M requests + 400,000 GB-seconds/month forever | **$2.1T market cap** (Amazon, 2024) / $574B revenue | Industry-standard serverless event-driven compute executing lightweight ETL, stream processing (Kinesis/Kafka/SQS), and DuckDB/Polars data pipelines on demand. |
| 2 | **[Google Cloud Run](https://cloud.google.com/run)** | $0.00002400 per vCPU-second + $0.00000250 per GiB-second | 2M requests + 360,000 vCPU-seconds + 180,000 GiB-seconds/month forever | **$2.0T market cap** (Alphabet, 2024) / $307B revenue | Fully managed serverless container platform running stateless HTTP services, event workers, and batch data jobs with scale-to-zero concurrency. |
| 3 | **[Snowflake](https://snowflake.com)** | ~$2.00/credit (Standard); ~$3.00/credit (Enterprise); ~$4.00/credit (Business Critical) | 30-day trial with $400 free credits; no perpetual free tier | **$55B market cap** (2024) / $2.8B ARR | Cloud Data Platform built around disaggregated multi-cluster virtual warehouses that spin up in seconds, auto-suspend when idle, and run Snowpark Python/SQL workloads. |
| 4 | **[Databricks Serverless Compute](https://databricks.com)** | DBU-based: ~$0.40/DBU (Serverless SQL); ~$0.55/DBU (Serverless Notebooks) | 14-day free trial with generous DBU allowance; no perpetual free tier | **$43B valuation** (2023) / $1.6B+ ARR | Instant-on, elastic lakehouse compute powering Serverless SQL Warehouses, Serverless Notebooks, and Serverless Workflows accelerated by Photon. |
| 5 | **[Palantir Foundry (Serverless Compute & Transforms)](https://palantir.com)** | Custom enterprise pricing; typically $100K+/year minimum | No public free tier; 30-day POC/trial available on request | **$50B+ valuation** (2024) / $2.2B+ revenue | Cloud data and AI platform providing elastic, auto-scaling Python/SQL data transformation compute and on-demand Ontology function execution without cluster management. |
| 6 | **[Cloudflare Workers](https://workers.cloudflare.com/)** | $5/month (Workers Paid) includes 10M requests; $0.50/M extra | 100,000 requests/day + 10ms CPU time/request free forever | **$32B market cap** (2024) / $1.3B revenue | Globally distributed edge compute platform powered by V8 isolates with zero cold starts, integrating directly with D1 SQLite, R2 object storage, and Queues. |
| 7 | **[Vercel (Fluid Compute & Edge Functions)](https://vercel.com)** | $20/month (Pro) includes 1M edge invocations; $0.60/M extra | 100GB bandwidth + 1M edge invocations/month free forever (Hobby) | **$3.25B valuation** (2023) / ~$100M+ ARR | Serverless frontend and edge compute cloud offering active CPU concurrency scaling, edge middleware, and direct integrations with Neon and Upstash. |
| 8 | **[Modal](https://modal.com)** | $0.79/GPU-hour (A10G); $0.000054/CPU-second; $0.000005/MiB-second | $30/month free credit (auto-applied); no perpetual free tier | **$2B+ valuation** (2024) / ~$50M+ ARR | Serverless cloud compute platform built for AI and data engineers, enabling sub-second container cold starts and instant scaling across thousands of CPUs and GPUs in pure Python. |
| 9 | **[Neon](https://neon.tech)** | $19/month (Scale) includes 50 compute hours + 50GB storage | 0.5 vCPU + 512MB RAM + 5GB storage + 190 compute hours/month free forever | **$500M+ valuation** (2023) / ~$10M+ ARR | Serverless PostgreSQL platform featuring separated storage and compute, scale-to-zero suspension, instant copy-on-write branching, and HTTP/WebSocket drivers. |
| 10 | **[MotherDuck](https://motherduck.com)** | $25/month (Pro) includes 100GB scanned; $25/TB extra | 10GB storage + 1TB scanned/month free forever (Community) | **$400M+ valuation** (2023) / ~$5M+ ARR | Serverless cloud analytics platform powered by DuckDB enabling hybrid local-and-cloud SQL execution, instant elasticity, and zero-ops Parquet querying. |

> **Notes**: Pricing reflects *starting/committed* tiers as of December 2024. Enterprise contracts often include significant discounts. Free tiers are "forever" unless marked as trial. Company size based on latest public valuation (private) or market cap (public) and reported ARR/revenue.

---

## Open-Source GitHub Projects 💻

Sorted by GitHub_Stars (descending). Each badge links to the project's stargazers page.

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Apache Spark](https://github.com/apache/spark)** [![Stars](https://img.shields.io/github/stars/apache/spark?style=social)](https://github.com/apache/spark/stargazers) | 38,000+ | Elastic Kubernetes Spark execution paired with remote shuffle services (Celeborn) to enable ephemeral, disaggregated batch and streaming data compute. |
| **[Ray](https://github.com/ray-project/ray)** [![Stars](https://img.shields.io/github/stars/ray-project/ray?style=social)](https://github.com/ray-project/ray/stargazers) | 32,000+ | Unified open-source distributed compute framework powering elastic Python data processing (Ray Data), distributed ML, and auto-scaling Kubernetes clusters (KubeRay). |
| **[Polars](https://github.com/pola-rs/polars)** [![Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social)](https://github.com/pola-rs/polars/stargazers) | 25,000+ | Blazing-fast, multi-threaded DataFrame library written in Rust on Apache Arrow—ideal for memory-efficient serverless ETL jobs without heavy JVM overhead. |
| **[OpenFaaS](https://github.com/openfaas/faas)** [![Stars](https://img.shields.io/github/stars/openfaas/faas?style=social)](https://github.com/openfaas/faas/stargazers) | 26,274 | Popular open-source serverless functions framework making it simple to package Python/Go/Node data handlers and ML models into auto-scaling Docker/Kubernetes containers. |
| **[DuckDB](https://github.com/duckdb/duckdb)** [![Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social)](https://github.com/duckdb/duckdb/stargazers) | 20,000+ | In-process analytical SQL engine widely embedded inside serverless functions (Lambda, Cloud Run, Workers) to query Parquet, CSV, and Iceberg data without external servers. |
| **[Firecracker](https://github.com/firecracker-microvm/firecracker)** [![Stars](https://img.shields.io/github/stars/firecracker-microvm/firecracker?style=social)](https://github.com/firecracker-microvm/firecracker/stargazers) | 16,000+ | AWS's open-source virtualization technology powering AWS Lambda and Fargate, launching secure, lightweight microVMs in milliseconds for multi-tenant serverless compute. |
| **[KEDA (Kubernetes Event-driven Autoscaling)](https://github.com/kedacore/keda)** [![Stars](https://img.shields.io/github/stars/kedacore/keda?style=social)](https://github.com/kedacore/keda/stargazers) | 10,769 | CNCF graduated event-driven autoscaler enabling any Kubernetes deployment or data worker to scale down to zero based on Kafka lag, SQS queues, Prometheus metrics, or cron schedules. |
| **[Neon (neondatabase/neon)](https://github.com/neondatabase/neon)** [![Stars](https://img.shields.io/github/stars/neondatabase/neon?style=social)](https://github.com/neondatabase/neon/stargazers) | 12,000+ | Open-source serverless PostgreSQL architecture separating stateless Postgres compute nodes from a distributed Rust Pageserver and Safekeeper WAL storage engine. |
| **[Apache Doris](https://github.com/apache/doris)** [![Stars](https://img.shields.io/github/stars/apache/doris?style=social)](https://github.com/apache/doris/stargazers) | 12,000+ | Cloud-native MPP analytical database supporting separation of stateless Compute Nodes (CN) from S3 object storage for elastic query scaling. |
| **[Temporal](https://github.com/temporalio/temporal)** [![Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social)](https://github.com/temporalio/temporal/stargazers) | 12,000+ | Durable execution orchestration coordinating long-running, fault-tolerant workflows across ephemeral serverless functions. |
| **[libSQL & Sqld (Turso)](https://github.com/libsql/libsql)** [![Stars](https://img.shields.io/github/stars/libsql/libsql?style=social)](https://github.com/libsql/libsql/stargazers) | 10,000+ | Open-source fork of SQLite engineered for serverless and edge compute with HTTP/WebSocket transport and embedded read replicas. |
| **[Dask](https://github.com/dask/dask)** [![Stars](https://img.shields.io/github/stars/dask/dask?style=social)](https://github.com/dask/dask/stargazers) | 11,000+ | Flexible open-source Python parallel computing library scaling Pandas and NumPy data pipelines dynamically across elastic cloud workers. |
| **[Fission](https://github.com/fission/fission)** [![Stars](https://img.shields.io/github/stars/fission/fission?style=social)](https://github.com/fission/fission/stargazers) | 8,958 | Fast, open-source serverless functions framework for Kubernetes featuring warm container pools for sub-100ms cold starts across Python, Node.js, Go, and Java. |
| **[Spin (Fermyon)](https://github.com/fermyon/spin)** [![Stars](https://img.shields.io/github/stars/fermyon/spin?style=social)](https://github.com/fermyon/spin/stargazers) | 8,500+ | Open-source developer framework for building and running ultra-fast, microservice-style WebAssembly (Wasm) serverless applications with sub-millisecond startup. |
| **[Litestream](https://github.com/benbjohnson/litestream)** [![Stars](https://img.shields.io/github/stars/benbjohnson/litestream?style=social)](https://github.com/benbjohnson/litestream/stargazers) | 8,500+ | Streaming SQLite WAL replication to S3 object storage, giving stateless serverless containers durable relational state. |
| **[StarRocks](https://github.com/StarRocks/starrocks)** [![Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social)](https://github.com/StarRocks/starrocks/stargazers) | 8,000+ | Cloud-native MPP analytical database supporting separation of stateless Compute Nodes (CN) from S3 object storage for elastic query scaling. |
| **[Benthos / Redpanda Connect](https://github.com/redpanda-data/benthos)** [![Stars](https://img.shields.io/github/stars/redpanda-data/benthos?style=social)](https://github.com/redpanda-data/benthos/stargazers) | 7,500+ | Stateless, low-footprint stream processor ideal for serverless container event transformations. |
| **[dlt (data load tool)](https://github.com/dlt-hub/dlt)** [![Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social)](https://github.com/dlt-hub/dlt/stargazers) | 6,500+ | Lightweight Python library purpose-built to run incremental data ingestion pipelines inside serverless functions and GitHub Actions. |
| **[Apache OpenWhisk](https://github.com/apache/openwhisk)** [![Stars](https://img.shields.io/github/stars/apache/openwhisk?style=social)](https://github.com/apache/openwhisk/stargazers) | 6,804 | Distributed, event-driven open-source serverless compute platform executing functions in response to incoming events at any scale. |
| **[Knative (Serving & Eventing)](https://github.com/knative/serving)** [![Stars](https://img.shields.io/github/stars/knative/serving?style=social)](https://github.com/knative/serving/stargazers) | 6,135 | CNCF incubating Kubernetes-based platform for building, deploying, and managing modern serverless, scale-to-zero container workloads and event-driven pipelines. |
| **[Apache DataFusion](https://github.com/apache/datafusion)** [![Stars](https://img.shields.io/github/stars/apache/datafusion?style=social)](https://github.com/apache/datafusion/stargazers) | 5,500+ | Extensible open-source query execution framework written in Rust using Apache Arrow, serving as the core compute engine for modern serverless SQL and Lakehouse systems. |
| **[Cloudflare workerd](https://github.com/cloudflare/workerd)** [![Stars](https://img.shields.io/github/stars/cloudflare/workerd?style=social)](https://github.com/cloudflare/workerd/stargazers) | 5,500+ | The official open-source JavaScript/WebAssembly runtime powering Cloudflare Workers, enabling self-hosted V8-isolate edge compute anywhere. |
| **[Karpenter](https://github.com/aws/karpenter)** [![Stars](https://img.shields.io/github/stars/aws/karpenter?style=social)](https://github.com/aws/karpenter/stargazers) | 5,500+ | Just-in-time Kubernetes node provisioning that rapidly spins up right-sized CPU/GPU instances for bursty data workloads. |
| **[wasmCloud](https://github.com/wasmCloud/wasmCloud)** [![Stars](https://img.shields.io/github/stars/wasmCloud/wasmCloud?style=social)](https://github.com/wasmCloud/wasmCloud/stargazers) | 4,500+ | CNCF open-source distributed WebAssembly application runtime providing portable, capability-driven serverless compute across clouds and edge devices. |
| **[Nuclio](https://github.com/nuclio/nuclio)** [![Stars](https://img.shields.io/github/stars/nuclio/nuclio?style=social)](https://github.com/nuclio/nuclio/stargazers) | 5,000+ | High-performance open-source serverless framework engineered specifically for real-time data science, streaming ingestion, and GPU-accelerated ML workloads. |
| **[Kata Containers](https://github.com/kata-containers/kata-containers)** [![Stars](https://img.shields.io/github/stars/kata-containers/kata-containers?style=social)](https://github.com/kata-containers/kata-containers/stargazers) | 4,000+ | Open-source container runtime utilizing lightweight hardware-isolated microVMs to deliver strong tenant isolation for serverless container platforms. |

**Frameworks for building custom systems**: Combine **Knative** or **KEDA + OpenFaaS** (scale-to-zero Kubernetes compute), **Firecracker** (secure microVM isolation), **DuckDB + Polars + dlt** (fast, low-memory serverless ETL & SQL processing), **Neon** or **libSQL** (disaggregated serverless database state), and **Temporal** (durable workflow orchestration) for a complete open-source Serverless Data Compute stack.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing, free tier, company size (for SaaS), and Stars_Count (for open-source).
4. Keep tables sorted (SaaS by company size descending, open-source by GitHub_Stars descending).
5. Open a PR!

---

## Disclaimer ⚠️

This list is curated for informational purposes only. Pricing, free tiers, and company valuations change frequently. Always verify details on official vendor sites before making architectural or purchasing decisions. Inclusion does not imply endorsement.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Data-Compute&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Data-Compute&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Data-Compute&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Data-Compute&type=date&legend=top-left)

---

## Support ❤️

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository to show your support
- 🍴 **Forking** it for your own customizations
- 📢 **Sharing** it with your network and colleagues
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to help maintain this project

Your support keeps this list updated and comprehensive. Thank you! 🙏

---

*Last updated: December 2026 | [Contribute](https://github.com/ishandutta2007/Awesome-Serverless-Data-Compute/blob/main/CONTRIBUTING.md) | [License](LICENSE)*
