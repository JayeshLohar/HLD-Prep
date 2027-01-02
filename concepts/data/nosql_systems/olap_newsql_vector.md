# OLAP, NewSQL, vector

## Columnar OLAP

Columnar OLAP databases store table data by column rather than by row, making them fast for analytical scans, aggregations, and reporting over millions or billions of rows. Instead of pulling entire records off disk just to average one metric, they read and compute on tight vertical slices.

* **Why columnar layout wins for analytics**:
  * **Column pruning**: Queries only read the columns referenced in `SELECT`, `WHERE`, and `GROUP BY`, skipping I/O on wide unused attributes.
  * **Strong compression**: Values inside a single column share the same type and distribution, so dictionary, run-length, delta, and Zstandard encodings shrink disk usage and boost cache density.
  * **Vectorised execution**: Engines process batches of column values in CPU registers and SIMD lanes instead of interpreting one row at a time, cutting per-tuple overhead and branch misses.

* **OLTP vs OLAP workload differences**:
  * **Access shape**: OLTP serves short point lookups, single-record updates, and high-concurrency transactions, whereas OLAP scans huge time ranges, groups, filters, and joins across millions of rows.
  * **Write model**: Row stores update records in place or via B-tree pages and WALs, whereas columnar OLAP favors batched appends, immutable segments, or micro-partitions with background merges → avoiding row-level lock contention during heavy reads.

* **Real-time OLAP vs cloud warehouses**:
  * **Ingestion style**: Real-time OLAP engines ingest streaming events (such as Kafka topics) directly into queryable segments for sub-second to single-digit-second freshness, whereas cloud warehouses rely more on micro-batches, bulk loads, or open-table lakehouse scans.
  * **Concurrency and latency**: Real-time OLAP targets high QPS and tight p95/p99 latency on user-facing dashboards, while cloud warehouses optimize compute isolation across teams, heavy ad-hoc joins, and predictable cost-per-scan for BI and data science.
  * **Other engines in each family**: Apache Druid and Apache Pinot sit with ClickHouse in the real-time group, and Amazon Redshift sits with Snowflake and BigQuery in the warehouse group. The three engines below are the representative ones to know well.

### ClickHouse

* **Engine and layout**: High-throughput columnar engine built around the `MergeTree` family. Data sits in sorted parts divided into granules (8,192 rows by default) with mark indexes and data-skipping indexes. Vectorised execution scans those slices fast.
* **Ingestion and mutations**: Absorbs streaming or batch appends into immutable parts and compacts them in the background. Specialized variants (`ReplacingMergeTree`, `SummingMergeTree`, `CollapsingMergeTree`) handle deduplication or rollups instead of row-level OLTP updates.
* **Operational trade-offs**: Gives fast responses and handles many queries at once on modest servers. You still need to pick shard keys carefully, leave spare CPU and disk room for background merges, and expect duplicate cleanup to happen over time rather than right away.
* **Best fit**: Sub-second product analytics, observability logs, telemetry, and high-QPS user-facing dashboards.

### Snowflake

* **Engine and layout**: Cloud-native warehouse split into three decoupled layers: cloud storage, virtual compute warehouses, and cloud services. Tables live as compressed, columnar micro-partitions (typically 50 to 500 MB uncompressed). Each partition tracks min/max ranges and distinct-value metadata for pruning.
* **Ingestion and mutations**: Favors bulk loads, micro-batches, and open-table lakehouse access (such as Apache Iceberg). Updates rewrite affected micro-partitions instead of mutating rows in place. That copy-on-write layout supports ACID transactions, Time Travel, and zero-copy cloning.
* **Operational trade-offs**: Isolates ETL and BI workloads cleanly across independent virtual warehouses with multi-cloud governance. Warehouse sizing, auto-suspend rules, and clustering depth drive credit spend.
* **Best fit**: Enterprise BI, cross-team ETL isolation, semi-structured analytics, and governed data sharing.

### BigQuery

* **Engine and layout**: Serverless cloud warehouse separating durable columnar storage from massively parallel slot execution. Compute slots talk to storage over a high-speed internal network.
* **Ingestion and mutations**: Handles streaming appends, batch loads, and external or lakehouse queries. Automatic partitioning, clustering, and metadata pruning cut scan size.
* **Operational trade-offs**: Eliminates cluster provisioning and absorbs bursty scans smoothly. Unpruned queries or poorly bounded slot commitments can cause sharp cost swings.
* **Best fit**: Ad-hoc SQL exploration, sudden analytical spikes, and low-ops analytics inside Google Cloud ecosystems.

<div align="center">
  <img src="diagrams/columnar_olap.svg" width="1200" />
</div>

<br>

---

## NewSQL

NewSQL databases keep SQL interfaces and ACID transactions while scaling writes and storage horizontally across distributed nodes. Instead of forcing your app to manage shards or give up strong consistency, they push distribution into the storage and consensus layers.

* **Core distributed mechanics**:
  * **Automatic sharding**: Tables split into contiguous key ranges or hash partitions that rebalance automatically as data grows.
  * **Consensus replication**: Each shard replicates across multiple nodes using Raft or Paxos so reads and writes survive machine or zone failures.
  * **Distributed transactions**: Multi-shard writes coordinate atomicity and isolation (commonly serializable snapshot isolation or strict serializability) across nodes.


* **Global consistency clocks**:
  * **TrueTime**: Hardware-backed bounded uncertainty intervals let coordinating nodes order transactions globally across regions with minimal lock wait.
  * **Hybrid logical clocks (HLC)**: Software clocks combine physical time with logical counters so commodity clusters track causality without specialized GPS or atomic hardware.

* **Trade-offs and when to pick NewSQL**:
  * **Cross-region write latency**: Consensus commits across distant regions add network round trips → strict global writes cost more latency than single-region primaries.
  * **Operational cost**: Extra replicas, Raft or Paxos traffic, and coordinator overhead raise infrastructure bills compared with a single relational server.
  * **Beats manual sharding**: Earns its keep when application-level sharding breaks cross-shard foreign keys, resharding, or multi-region failover.

### Google Cloud Spanner

* **Architecture**: Globally distributed relational engine built on Paxos-replicated data splits and **TrueTime** hardware clocks. Queries run over GoogleSQL or PostgreSQL interfaces on top of a distributed storage layer that splits and rebalances ranges automatically.
* **Transactions and consistency**: Delivers external consistency (strict serializability) across regions without relying on ad-hoc application locks. Commit-wait bounds clock uncertainty so reads see globally ordered writes.
* **Operational trade-offs**: Removes shard management and handles regional failover cleanly. Cross-region writes still pay network round-trip latency, and costs stay higher than single-node databases.
* **Best fit**: Mission-critical global OLTP on Google Cloud where strict cross-region consistency matters more than lowest hardware cost.

### CockroachDB

* **Architecture**: Range-sharded, Raft-replicated distributed SQL database with PostgreSQL wire compatibility. Tables split into 64 MB-style ranges (configurable in practice) that move automatically across nodes, zones, or cloud regions.
* **Transactions and consistency**: Uses Raft consensus per range and MVCC with serializable isolation by default. Geo-partitioning and leaseholder controls let you pin data near users or survive zone and region outages.
* **Operational trade-offs**: Gives Postgres-familiar SQL and automated recovery across multi-region setups. Cross-region writes add latency, and poor primary-key choices (like sequential IDs) can create hot ranges.
* **Best fit**: Multi-region or multi-cloud Postgres-style OLTP needing automated failover and strong consistency.

### TiDB

* **Architecture**: Modular distributed SQL system separating stateless SQL execution nodes from storage. Row data lives in **TiKV** (Raft-replicated key-value shards), and optional **TiFlash** replicas keep columnar copies for analytical queries.
* **Transactions and consistency**: Speaks the MySQL protocol and coordinates distributed ACID transactions using MVCC and a placement/timestamp coordinator. HTAP routing lets transactional and near-real-time analytical reads share one cluster.
* **Operational trade-offs**: Scales past a single MySQL primary while keeping familiar client tooling. Running SQL, TiKV, TiFlash, and placement components adds operational tuning compared with a single box.
* **Best fit**: MySQL-compatible teams scaling beyond one primary or running mixed transactional and near-live analytical queries.

<div align="center">
  <img src="diagrams/newsql.svg" width="1200" />
</div>

<br>

---

## Vector databases

Vector databases store high-dimensional embeddings (dense arrays of floating-point numbers representing text, images, audio, or code) and retrieve the closest matches based on meaning rather than exact keyword overlap.

* **Embeddings and similarity metrics**:
  * **What embeddings are**: Machine learning models convert content into arrays of hundreds or thousands of numbers so items with similar meaning sit close together in geometric space.
  * **Cosine similarity**: Measures the angle between two vectors, ignoring vector length. That makes it a common default for variable-length text where direction matters more than magnitude.
  * **Dot product**: Multiplies matching coordinates and sums them up. It runs fast and works well when vectors are already normalized or when models encode confidence into vector length.
  * **Euclidean distance (L2)**: Measures the straight-line geometric distance between two points. Smaller values mean closer matches, and it is sensitive to differences in scale or magnitude.

* **Exact vs approximate nearest neighbour (ANN)**:
  * **Exact search (k-NN)**: Compares the query vector against every stored vector in the table. Recall is guaranteed to be 100%, but latency and CPU cost grow linearly and become too slow at millions of records.
  * **ANN search**: Uses specialized indexes to skip most of the dataset and check only promising candidates. You trade a small, tunable dip in recall for much lower latency and better throughput.

* **Index types and metadata filtering**:
  * **HNSW (Hierarchical Navigable Small World)**: Organizes vectors into stacked proximity graphs. Upper layers act like highways for long jumps and lower layers refine the local neighborhood → giving very low latency and high recall, though it uses more RAM and takes longer to build.
  * **IVF (Inverted File Index)**: Groups vectors into clusters around representative centroids. At query time, the engine only searches the few closest clusters (often paired with compression techniques like quantization), keeping memory usage lower at a slight recall or tuning cost.
  * **Metadata filtering**: Real apps rarely want pure similarity alone. They combine vector search with scalar rules (such as tenant ID, user permissions, date range, or category) using pre-filtering before the vector search, post-filtering after it, or fused filtering during index traversal so access rules and constraints stay accurate.


* **Dedicated stores vs existing databases**:
  * **Typical uses**: Semantic search, product or media recommendations, near-duplicate detection, and retrieval-augmented generation (RAG) to feed relevant context to LLMs.
  * **Dedicated vector databases**: Purpose-built for distributed ANN scaling, multi-tenant isolation, vector-specific quantization, and high-QPS similarity workloads. You gain specialization, but you also run or pay for another data store and keep it in sync with your primary database.
  * **Bolted-on extensions**: Adding vector support to an existing relational or search engine keeps joins, foreign keys, ACID transactions, backups, and access controls in one place. That is simpler operationally and works well until extreme vector scale or dedicated tuning forces a split.

### Pinecone

* **Positioning**: Fully managed vector database built for low-latency similarity search, namespace-based multi-tenancy, and metadata filtering.
* **Operational trade-offs**: Removes cluster sizing, shard management, and index maintenance. You trade self-hosting control for a managed cloud service and usage-based billing.
* **Best fit**: Teams wanting serverless or managed vector retrieval without running distributed index infrastructure.

### Milvus

* **Positioning**: Open-source distributed vector database designed for high-scale embeddings, separating query nodes, index builders, and object-backed segment storage.
* **Operational trade-offs**: Offers flexible index choices (including HNSW, IVF, and disk-backed options), horizontal sharding, and strong throughput at billion-vector scale. Running the distributed components in production takes more operational effort than a single-node extension.
* **Best fit**: Large self-hosted or cloud-native vector workloads that need custom index tuning and horizontal scale.

### pgvector

* **Positioning**: PostgreSQL extension that adds vector column types, similarity distance operators, and both HNSW and IVF indexes directly inside standard Postgres tables.
* **Operational trade-offs**: Lets you join embeddings with relational rows under full ACID transactions with zero sync pipeline. At massive vector counts or very high concurrent write rates, RAM pressure and Postgres vacuum/index maintenance require careful tuning.
* **Best fit**: Applications where embeddings live alongside structured relational data and you want one database to operate.

<div align="center">
  <img src="diagrams/vector_databases.svg" width="1200" />
</div>

