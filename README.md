![Awesome High-Performance Cloud Database](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Category-Cloud%20Databases-blue.svg?style=flat-square" alt="Cloud Databases" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome High-Performance Cloud Database

## 🌐 Top High-Performance Cloud Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Distributed NewSQL & Geo-Replicated OLTP, Massively Parallel Processing (MPP) Cloud Data Warehouses, Vectorized HTAP Engines & Cloud-Native Storage Separation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / managed cloud database services** and **open-source projects** for **High-Performance Cloud Databases**. These systems separate compute from storage, scale transactional (OLTP) and analytical (OLAP/HTAP) workloads horizontally across availability zones and global regions, and leverage Raft/Paxos consensus, NVMe/RDMA smart storage offload, and SIMD vectorized execution to deliver deterministic sub-millisecond latency and petabyte-scale throughput.

**Examples** include Oracle Exadata Cloud Service, Snowflake, Amazon Aurora, Google Cloud Spanner, SingleStore, CockroachDB Cloud, Databricks (SQL / Lakehouse), Teradata VantageCloud, TiDB Cloud, and YugabyteDB Aeon.

**Open-source emphasis**: This section is heavily expanded with every major active project for distributed NewSQL & Spanner-class OLTP engines (`TiDB`, `YugabyteDB`, `CockroachDB`, `OceanBase`, `Vitess`, `Citus`), high-throughput MPP analytical & HTAP warehouses (`ClickHouse`, `StarRocks`, `Apache Doris`, `Apache Cloudberry`, `Trino`, `DuckDB`), cloud-native serverless Postgres & storage engines (`Neon`, `CloudNativePG`, `OrioleDB`), and ultra-fast NoSQL/KV/in-memory/time-series engines (`Dragonfly`, `Valkey`, `ScyllaDB`, `TigerBeetle`, `FoundationDB`, `QuestDB`, `Apache Cassandra`) — ideal for database architects, cloud platform engineers, SREs, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Cloud Database & DBaaS market is estimated at **$26 billion to $29.5 billion in 2026** (up from ~$20B–$25.5B in 2025), expanding at a **16%–21% CAGR** driven by enterprise cloud migration, lakehouse consolidation, and AI/vector data workloads. Structurally, the market is **vertically concentrated** at the infrastructure layer—dominated by hyperscalers (AWS, Google, Microsoft, Oracle)—while remaining **functionally fragmented** at the database engine and application tier, where specialized NewSQL, MPP, HTAP, and open-source engines compete for developer mindshare.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Spanner](https://google.com)** | Globally distributed, strongly consistent relational database utilizing TrueTime atomic clocks and Paxos consensus to deliver external consistency, 99.999% availability, and unlimited horizontal scale. | $0.09/hr per 100 Processing Units (~$65/mo; $0.90/hr per full node) | 90-day Free Trial Instance (up to 10 GiB storage) + $300 new customer GCP credit for 90 days | ~$3.6T market cap (~$471.1B TTM revenue) |
| **[Amazon Aurora (Aurora PostgreSQL, MySQL & DSQL)](https://amazon.com)** | Cloud-native relational database engine engineered by AWS with a distributed, quorum-based storage subsystem delivering up to 5x MySQL and 3x PostgreSQL throughput with instant crash recovery. | $0.12/ACU-hour (Aurora Serverless v2 Standard; $0.156/ACU-hour I/O-Optimized) | 12-month AWS Free Tier ($200 promotional credits; Aurora Serverless v2 capped at 4 ACUs & 1 GiB storage) | ~$2.97T market cap (~$797.5B TTM revenue) |
| **[Oracle Exadata Cloud Service (ExaCS & Exascale)](https://oracle.com)** | Enterprise cloud database platform pairing Oracle Database with RDMA-connected NVMe smart storage servers, SQL smart-scan offload, and Autonomous Database self-tuning. | $0.336/ECPU/hr (License Included) or $0.0807/ECPU/hr (BYOL) + $0.0375/ECPU/hr RDMA compute | 30-day OCI Free Trial with $300 in cloud credits | ~$377B market cap (~$67.4B FY26 revenue) |
| **[Databricks (Databricks SQL & Lakehouse)](https://databricks.com)** | Unified cloud data intelligence platform powered by the native C++ Photon vectorized query engine over Delta Lake and Apache Iceberg with Unity Catalog governance. | $0.22/DBU (SQL Classic), $0.55/DBU (SQL Pro), $0.55–$0.70+/DBU (SQL Serverless) | 14-day Free Trial with platform DBU credits (underlying cloud VMs billed separately for Classic/Pro) | $236B valuation ($8B+ revenue run-rate) |
| **[Snowflake](https://snowflake.com)** | Cloud-native data platform separating elastic multi-cluster MPP compute warehouses from centralized cloud object storage with zero-copy sharing, Hybrid Tables, and Iceberg support. | $2.00/credit (Standard Edition, AWS US East; $3.00/credit Enterprise) | 30-day Free Trial with $400 in usage credits | ~$105B market cap (~$4.68B FY26 revenue) |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Cloud-native distributed SQL database automatically range-sharding tables across regions with Raft consensus, survivable multi-region resilience, and PostgreSQL wire compatibility. | $0.20 per 1M Request Units + $0.50/GiB/month storage (beyond free tier) | Forever-free Basic plan: 50M Request Units/month and 10 GiB storage ($15/mo credit) | $5B valuation (~$150M+ est. revenue) |
| **[TiDB Cloud](https://pingcap.com)** | Serverless and dedicated cloud HTAP database built on TiDB and TiKV providing MySQL compatibility, automatic Region horizontal sharding, and real-time TiFlash columnar analytics. | $0.10 per 1M Request Units + $0.20/GiB-mo row storage + $0.05/GiB-mo columnar | Forever-free Starter (up to 5 instances): 50M RUs/mo, 5 GiB row & 5 GiB columnar per instance (250M RUs, 25 GiB each org-wide) | $3B valuation (~$70M+ est. revenue) |
| **[Teradata VantageCloud](https://teradata.com)** | Enterprise cloud analytics and data platform delivering massively parallel processing (MPP), workload management, and hybrid multi-cloud deployment at petabyte scale. | ~$4.80–$7.20+/hr compute + ~$23/TB/month storage | 30-day Vantage Free Trial | ~$2.95B market cap (~$1.67B TTM revenue) |
| **[YugabyteDB Aeon](https://yugabyte.com)** | Fully managed distributed PostgreSQL-compatible database delivering active-active multi-region writes, geo-partitioned data residency, and resilient tablet sharding. | $0.17/vCPU-hr (~$125/vCPU/mo) Standard; $0.25/vCPU-hr (~$167/vCPU/mo) Professional | Forever-free Sandbox cluster: 10 GB storage, single node (auto-pauses after 10 days inactive, deleted after 15) | $1.3B valuation (~$45M–$112M est. revenue) |
| **[SingleStore (SingleStore Helios)](https://singlestore.com)** | Distributed in-memory rowstore and disk-backed columnstore HTAP cloud database executing sub-millisecond operational transactions and real-time analytical SQL with LLVM compilation. | $0.99/hr (S-00: 2 vCPU, 16 GB RAM, 0.25 CR/hr at $3.96/credit) + $0.023/GB/mo storage | Forever-free Shared Edition (1 GB compressed storage) + $500 free trial credits for Standard | ~$500M buyout valuation ($1.3B peak; $123M+ ARR) |

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub stars descending)*

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Apache-2.0 ultra-fast column-oriented OLAP database utilizing SIMD vectorization, runtime JIT compilation, and tiered S3/NVMe storage to query billions of rows in milliseconds.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  MIT-licensed high-performance in-process vectorized analytical SQL database querying Parquet, Iceberg, JSON, and cloud object storage directly with zero cluster setup.

- **[TiDB (`pingcap/tidb`)](https://github.com/pingcap/tidb)** [![GitHub Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Apache-2.0 CNCF graduated distributed NewSQL HTAP database combining a MySQL-compatible stateless SQL layer (TiDB in Go) with Raft-replicated transactional storage.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com/cockroachdb/cockroach)** [![GitHub Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  BSL-1.1 / open-source distributed SQL database written in Go automatically splitting data into Raft-replicated ranges with serializable ACID transactions and zero-downtime schema changes.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  BSL-1.1 modern in-memory datastore fully compatible with Redis & Memcached APIs, utilizing shared-nothing thread-per-core architecture to achieve millions of ops/sec per node.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  BSD-3-Clause Linux Foundation open-source high-performance key-value store continuing the Redis lineage with multi-threaded I/O and cluster-wide scalability.

- **[Neon (`neondatabase/neon`)](https://github.com/neondatabase/neon)** [![GitHub Stars](https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white)](https://github.com/neondatabase/neon/stargazers)  
  Apache-2.0 open-source serverless PostgreSQL architecture separating compute from a custom multi-tenant, copy-on-write cloud storage engine (`Pageserver` + `Safekeepers`) for instant branching and scale-to-zero.

- **[Vitess (`vitessio/vitess`)](https://github.com/vitessio/vitess)** [![GitHub Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated Apache-2.0 horizontal sharding and clustering system for MySQL (powering PlanetScale, Slack, and YouTube) with transparent query routing, connection pooling, and online resharding.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com/tigerbeetle/tigerbeetle)** [![GitHub Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers)  
  Apache-2.0 distributed financial accounting database written in Zig engineered for mission-critical, strictly serializable OLTP clearing (1M+ TPS) with deterministic simulation testing.

- **[QuestDB (`questdb/questdb`)](https://github.com/questdb/questdb)** [![GitHub Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  Apache-2.0 high-throughput time-series SQL database utilizing SIMD instructions, memory-mapped storage, and zero-GC ingestion.

- **[TiKV (`tikv/tikv`)](https://github.com/tikv/tikv)** [![GitHub Stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  CNCF graduated Apache-2.0 distributed transactional key-value database written in Rust providing Raft consensus and RocksDB-backed ACID storage.

- **[FoundationDB (`apple/foundationdb`)](https://github.com/apple/foundationdb)** [![GitHub Stars](https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white)](https://github.com/apple/foundationdb/stargazers)  
  Apache-2.0 distributed, ordered transactional key-value store engineered by Apple as a rock-solid foundation for cloud-native databases.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Apache-2.0 high-concurrency MPP real-time analytical database engineered with a vectorized pipeline execution engine, inverted indexes, and decoupled compute-storage architecture.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com/scylladb/scylladb)** [![GitHub Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers)  
  AGPL-3.0 high-performance C++ rewrite of Apache Cassandra utilizing a shared-nothing, shard-per-core Seastar architecture to eliminate GC pauses and saturate modern NVMe arrays.

- **[Apache Druid (`apache/druid`)](https://github.com/apache/druid)** [![GitHub Stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  Apache-2.0 real-time analytics database designed for fast slice-and-dice OLAP queries on high-concurrency streaming and batch event data.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Apache-2.0 distributed MPP SQL query engine delivering fast interactive analytics across petabyte-scale Apache Iceberg, Delta Lake, S3, and federated operational databases.

- **[Citus (`citusdata/citus`)](https://github.com/citusdata/citus)** [![GitHub Stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  AGPL-3.0 PostgreSQL extension transforming Postgres into a horizontally sharded distributed database via hash-distributed tables and parallel scatter-gather execution.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Apache-2.0 next-generation sub-second MPP analytical database featuring a native C++ SIMD vectorized engine, Cost-Based Optimizer (CBO), real-time updates, and direct Iceberg/Delta lakehouse queries.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com/yugabyte/yugabyte-db)** [![GitHub Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  Apache-2.0 high-performance distributed SQL database reusing the PostgreSQL query layer atop a Raft-replicated, auto-sharded DocDB storage engine for Spanner-like global consistency.

- **[OceanBase (`oceanbase/oceanbase`)](https://github.com/oceanbase/oceanbase)** [![GitHub Stars](https://img.shields.io/github/stars/oceanbase/oceanbase?style=social&color=white)](https://github.com/oceanbase/oceanbase/stargazers)  
  Apache-2.0 enterprise-grade distributed relational database built in C++ with Paxos consensus, LSM-tree storage compression, MySQL/Oracle compatibility, and HTAP execution.

- **[Apache Cassandra (`apache/cassandra`)](https://github.com/apache/cassandra)** [![GitHub Stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers)  
  Apache-2.0 battle-tested distributed wide-column NoSQL database engineered for linear horizontal scalability, multi-datacenter replication, and zero single points of failure.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF sandbox Apache-2.0 Kubernetes operator automating high-availability PostgreSQL clusters with native streaming replication, automated failover, and S3/GCS continuous WAL PITR backups.

- **[Apache Pinot (`apache/pinot`)](https://github.com/apache/pinot)** [![GitHub Stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Apache-2.0 real-time distributed OLAP datastore engineered for low-latency, high-throughput user-facing analytical queries.

- **[OrioleDB (`orioledb/orioledb`)](https://github.com/orioledb/orioledb)** [![GitHub Stars](https://img.shields.io/github/stars/orioledb/orioledb?style=social&color=white)](https://github.com/orioledb/orioledb/stargazers)  
  MIT-licensed modern cloud-native storage engine for PostgreSQL eliminating transaction ID wraparound, page-level bloat, and buffer-mapping bottlenecks with undo logs and S3-tiered storage.

- **[Apache Cloudberry (`apache/cloudberry`)](https://github.com/apache/cloudberry)** [![GitHub Stars](https://img.shields.io/github/stars/apache/cloudberry?style=social&color=white)](https://github.com/apache/cloudberry/stargazers)  
  Apache-2.0 open-source massively parallel processing (MPP) data warehouse derived from Greenplum Database engineered for large-scale enterprise analytics and lakehouse federation.

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-High-Performance-Cloud-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-High-Performance-Cloud-Database&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-High-Performance-Cloud-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-High-Performance-Cloud-Database&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome High-Performance Cloud Database**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new cloud databases & open-source engines
- 📢 **Share** it with your team, SREs, and data engineering community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)
