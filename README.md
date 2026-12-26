# Awesome-High-Performance-Cloud-Database

# Top High-Performance Cloud Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Distributed NewSQL & Geo-Replicated OLTP, Massively Parallel Processing (MPP) Cloud Data Warehouses, Vectorized HTAP Engines & Cloud-Native Storage Separation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / managed cloud database services** and **open-source projects** for **High-Performance Cloud Databases**. These systems separate compute from storage, scale transactional (OLTP) and analytical (OLAP/HTAP) workloads horizontally across availability zones and global regions, and leverage Raft/Paxos consensus, NVMe/RDMA smart storage offload, and SIMD vectorized execution to deliver deterministic sub-millisecond latency and petabyte-scale throughput.

**Examples** include Oracle Exadata Cloud Service, Snowflake, Amazon Aurora, Google Cloud Spanner, SingleStore, CockroachDB Cloud, Databricks (SQL / Lakehouse), Teradata VantageCloud, TiDB Cloud, and YugabyteDB Aeon (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for distributed NewSQL & Spanner-class OLTP engines (`TiDB`, `YugabyteDB`, `CockroachDB`, `OceanBase`, `Vitess`, `Citus`), high-throughput MPP analytical & HTAP warehouses (`ClickHouse`, `StarRocks`, `Apache Doris`, `Greenplum / Cloudberry`, `Trino`, `DuckDB`), cloud-native serverless Postgres & storage engines (`Neon`, `CloudNativePG`, `OrioleDB`), and ultra-fast NoSQL/KV engines (`ScyllaDB`, `TigerBeetle`, `FoundationDB`) — ideal for database architects, cloud platform engineers, SREs, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Exadata Cloud Service (ExaCS & Exascale)](https://oracle.com)**  
  Enterprise cloud database platform pairing Oracle Database with RDMA-connected NVMe smart storage servers, SQL smart-scan offload, and Autonomous Database self-tuning.

- **[Snowflake](https://snowflake.com)**  
  Cloud-native data platform separating elastic multi-cluster MPP compute warehouses from centralized cloud object storage with zero-copy sharing, Hybrid Tables, and Iceberg support.

- **[Amazon Aurora (Aurora PostgreSQL, MySQL & DSQL)](https://amazon.com)**  
  Cloud-native relational database engine engineered by AWS with a distributed, quorum-based storage subsystem delivering up to 5x MySQL and 3x PostgreSQL throughput with instant crash recovery.

- **[Google Cloud Spanner](https://google.com)**  
  Globally distributed, strongly consistent relational database utilizing TrueTime atomic clocks and Paxos consensus to deliver external consistency, 99.999% availability, and unlimited horizontal scale.

- **[SingleStore (SingleStore Helios)](https://singlestore.com)**  
  Distributed in-memory rowstore and disk-backed columnstore HTAP cloud database executing sub-millisecond operational transactions and real-time analytical SQL with LLVM compilation.

- **[CockroachDB Cloud](https://cockroachlabs.com)**  
  Cloud-native distributed SQL database automatically range-sharding tables across regions with Raft consensus, survivable multi-region resilience, and PostgreSQL wire compatibility.

- **[Databricks (Databricks SQL & Lakehouse)](https://databricks.com)**  
  Unified cloud data intelligence platform powered by the native C++ Photon vectorized query engine over Delta Lake and Apache Iceberg with Unity Catalog governance.

- **[Teradata VantageCloud](https://teradata.com)**  
  Enterprise cloud analytics and data platform delivering massively parallel processing (MPP), workload management, and hybrid multi-cloud deployment at petabyte scale.

- **[TiDB Cloud](https://pingcap.com)**  
  Serverless and dedicated cloud HTAP database built on TiDB and TiKV providing MySQL compatibility, automatic Region horizontal sharding, and real-time TiFlash columnar analytics.

- **[YugabyteDB Aeon](https://yugabyte.com)**  
  Fully managed distributed PostgreSQL-compatible database delivering active-active multi-region writes, geo-partitioned data residency, and resilient tablet sharding.

## Open-Source GitHub Projects

- **[TiDB (`pingcap/tidb`) & TiKV (`tikv/tikv`)](https://github.com)**  
  Apache-2.0 CNCF graduated distributed NewSQL HTAP database combining a MySQL-compatible stateless SQL layer (TiDB in Go) with a Raft-replicated transactional key-value store (TiKV in Rust).

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com)**  
  Apache-2.0 high-performance distributed SQL database reusing the PostgreSQL query layer atop a Raft-replicated, auto-sharded DocDB storage engine for Spanner-like global consistency.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  
  BSL-1.1 / open-source distributed SQL database written in Go automatically splitting data into Raft-replicated ranges with serializable ACID transactions and zero-downtime schema changes.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Apache-2.0 ultra-fast column-oriented OLAP database utilizing SIMD vectorization, runtime JIT compilation, and tiered S3/NVMe storage to query billions of rows in milliseconds.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com)**  
  Apache-2.0 next-generation sub-second MPP analytical database featuring a native C++ SIMD vectorized engine, Cost-Based Optimizer (CBO), real-time updates, and direct Iceberg/Delta lakehouse queries.

- **[Apache Doris (`apache/doris`)](https://github.com)**  
  Apache-2.0 high-concurrency MPP real-time analytical database engineered with a vectorized pipeline execution engine, inverted indexes, and decoupled compute-storage architecture.

- **[Neon (`neondatabase/neon`)](https://github.com)**  
  Apache-2.0 open-source serverless PostgreSQL architecture separating compute from a custom multi-tenant, copy-on-write cloud storage engine (`Pageserver` + `Safekeepers`) for instant branching and scale-to-zero.

- **[OceanBase (`oceanbase/oceanbase`)](https://github.com)**  
  Apache-2.0 enterprise-grade distributed relational database built in C++ with Paxos consensus, LSM-tree storage compression, MySQL/Oracle compatibility, and HTAP execution.

- **[Vitess (`vitessio/vitess`)](https://github.com)**  
  CNCF graduated Apache-2.0 horizontal sharding and clustering system for MySQL (powering PlanetScale, Slack, and YouTube) with transparent query routing, connection pooling, and online resharding.

- **[Citus (`citusdata/citus`)](https://github.com)**  
  AGPL-3.0 PostgreSQL extension transforming Postgres into a horizontally sharded distributed database via hash-distributed tables and parallel scatter-gather execution.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com)**  
  AGPL-3.0 high-performance C++ rewrite of Apache Cassandra utilizing a shared-nothing, shard-per-core Seastar architecture to eliminate GC pauses and saturate modern NVMe arrays.

- **[Apache Cloudberry (`apache/incubator-cloudberry`)](https://github.com)**  
  Apache-2.0 open-source massively parallel processing (MPP) data warehouse derived from Greenplum Database engineered for large-scale enterprise analytics and lakehouse federation.

- **[OrioleDB (`orioledb/orioledb`)](https://github.com)**  
  MIT-licensed modern cloud-native storage engine for PostgreSQL eliminating transaction ID wraparound, page-level bloat, and buffer-mapping bottlenecks with undo logs and S3-tiered storage.

- **[Trino (`trinodb/trino`)](https://github.com)**  
  Apache-2.0 distributed MPP SQL query engine delivering fast interactive analytics across petabyte-scale Apache Iceberg, Delta Lake, S3, and federated operational databases.

- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  
  MIT-licensed high-performance in-process vectorized analytical SQL database querying Parquet, Iceberg, JSON, and cloud object storage directly with zero cluster setup.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com)**  
  Apache-2.0 distributed financial accounting database written in Zig engineered for mission-critical, strictly serializable OLTP clearing (1M+ TPS) with deterministic simulation testing.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com)**  
  CNCF sandbox Apache-2.0 Kubernetes operator automating high-availability PostgreSQL clusters with native streaming replication, automated failover, and S3/GCS continuous WAL PITR backups.

### Additional Strong Open-Source Options

- **[FoundationDB (`apple/foundationdb`)](https://github.com)** for an Apache-2.0 distributed, ordered transactional key-value store engineered by Apple as a rock-solid foundation for cloud-native databases.
- **[Apache Druid (`apache/druid`)](https://github.com)** and **[Apache Pinot (`apache/pinot`)](https://github.com)** for sub-second real-time streaming OLAP databases powering high-concurrency operational and user-facing analytics.
- **[QuestDB (`questdb/questdb`)](https://github.com)** for an Apache-2.0 high-throughput time-series SQL database utilizing SIMD instructions, memory-mapped storage, and zero-GC ingestion.
