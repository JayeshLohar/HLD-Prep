# Graph, time-series, search

Specialised NoSQL engines solve shapes where key-value, document, or wide-column stores either struggle or force awkward workarounds: deep relationship hops, high-rate time-stamped telemetry, and full-text relevance queries.

## Graph

Graph databases store entities and their connections directly so walking links stays fast as the network grows. Instead of stitching foreign keys across tables at query time, relationships are first-class records.

* **Property graph model**:
  * **Nodes**: Entities (such as users, accounts, or devices) carrying labels and key-value properties.
  * **Edges**: Directed, typed relationships connecting two nodes, also holding properties (such as timestamps, weights, or amounts).
  * **Why traversals beat multi-way joins**: Following edges from a starting node jumps directly along stored adjacency links rather than scanning, hashing, or sorting huge join tables on every hop → latency stays much steadier on deep relationship queries.

* **Query languages at a glance**:
  * **Cypher / openCypher**: Declarative pattern-matching syntax that draws ASCII-like paths to describe the relationships you want to find.
  * **Gremlin**: Step-by-step traversal language focused on walking vertices and edges imperatively.
  * **SPARQL**: Standard query language for RDF triple graphs (subject, predicate, object) rather than labeled property graphs.

* **Typical uses**:
  * **Social graphs and recommendations**: Finding mutual connections, shared interests, and multi-hop collaborative signals.
  * **Fraud rings and supply chains**: Spotting shared devices, circular transfers, and upstream dependencies across many hops.
  * **Knowledge graphs**: Linking concepts, ontologies, and entities for search, provenance, and retrieval.

* **Limits and watch-outs**:
  * **Hard to shard**: Connected subgraphs span boundaries, so naive partitioning turns multi-hop queries into cross-node chatter.
  * **Supernodes and deep traversals**: Unbounded fan-out on celebrity or hub nodes explodes memory and latency even with good indexes.

### Neo4j

* **Storage and engine**: Native property-graph engine using the **block** storage format as the default for new databases in both Community and Enterprise editions, with inlining and locality optimizations for fast traversals and high scale.
* **Querying and AI support**: Speaks Cypher (converging with the GQL standard), supports vector properties and indexing alongside graph traversals, and integrates with Neo4j Aura features like GenAI assistants and property-based access control.
* **Cluster and scaling model**: Uses Raft-based primary clusters for fault-tolerant writes, asynchronous secondary replicas for read scaling, composite databases, and property sharding to scale large graphs without manual fragmentation.
* **Operational trade-offs**: Single-database writes still rely on cluster coordination, and memory sizing plus online or rolling upgrade planning remain critical for predictable tail latency.

### Amazon Neptune

* **Storage and engine**: Managed AWS graph database built on multi-AZ cluster storage with a dictionary-encoded graph model, lookup caches, and the **DFE** query execution engine.
* **Querying and standards**: Supports openCypher, Gremlin, and SPARQL over shared graph storage, plus bulk loading from S3, query plan caching, and optional OpenSearch full-text search integration.
* **Transactions and durability**: Delivers ACID-style transaction semantics with configurable isolation levels, automated storage failover across replicas, and IAM or tag-based access controls.
* **Operational trade-offs**: Removes disk and OS management and ties you to AWS VPC networking, instance sizing, and separate analytical or graph-algorithm workloads when heavy in-memory scans are needed.

<div align="center">
  <img src="diagrams/graph_databases.svg" width="1200" />
</div>

<br>

---

## Time-series

Time-series databases are built for append-heavy, time-stamped records (such as CPU metrics, IoT sensors, and application telemetry) where recent windows are queried constantly and older history either expires or rolls up into summaries.

* **Data model**:
  * **Series identity**: A metric or measurement name plus a set of key-value tags or labels (such as `host` or `region`) identifies one unique stream, and each sample attaches a timestamp and numeric or structured field values.
  * **Time-chunked layout**: Data groups into time windows (chunks, partitions, or blocks) so recent data stays warm in cache and old partitions drop cleanly without fragmenting the rest of the table.

* **Write path, compression, retention, and downsampling**:
  * **High-throughput ingestion**: Append-oriented buffers, WALs, and batch flushes absorb bursts sequentially, avoiding the heavy random page splits common in row-oriented B-tree updates.
  * **Compression**: Regular intervals and slowly changing values shrink dramatically using delta, delta-of-delta, XOR-style float encoding, and dictionary or run-length compression.
  * **Retention policies**: Expiration drops or unlinks whole time chunks instead of executing slow row-by-row `DELETE` statements that create dead tuples or tombstones.
  * **Downsampling**: Background jobs or continuous aggregates compute min, max, average, and percentiles over wider buckets (such as 5-minute or hourly windows) so multi-month dashboards do not scan raw points.

* **High-cardinality tag problems**:
  * **Index and memory blow-up**: Putting unbounded IDs (such as `request_id`, `trace_id`, or raw `user_id`) in tags creates millions of active series, starving inverted tag indexes, compaction threads, and RAM.
  * **Query and compaction drag**: Fragmented series scatter reads across blocks and slow down label scans → keep high-uniqueness identifiers in fields, logs, or traces instead of indexed series tags.

### InfluxDB

* **Storage and engine**: Purpose-built time-series engine built on Apache Arrow, DataFusion, and Parquet files over object storage (separating compute from storage), with measurements, tags, fields, and time partitions.
* **Write and query flow**: Incoming line protocol validates, buffers in memory, flushes to a WAL, and persists into sorted columnar Parquet files while merging small files via background compaction.
* **Cardinality and fit**: Handles high-cardinality tags far better than legacy inverted-index layouts and fits IoT, telemetry, and high-ingest pipelines, though schema discipline and compaction budgets still shape cost.

### TimescaleDB

* **Storage and engine**: PostgreSQL extension organizing time-series tables into **hypertables** and time-bounded **chunks**, keeping recent chunks hot in rowstore while converting older chunks into columnar batches.
* **Querying and rollups**: Supports full SQL joins with relational metadata, **continuous aggregates** (incremental materialized views with refresh policies), and chunk-level retention or tiered storage.
* **Strengths and trade-offs**: Ideal when teams want Postgres ecosystems, transactions, and relational joins alongside metrics, though chunk sizing, connection pooling, and index upkeep still matter at extreme write rates.

### Prometheus TSDB

* **Storage and engine**: Pull-based monitoring engine storing a local WAL, an in-memory head block, and immutable time blocks on disk for fast scraping, alerting, and PromQL queries.
* **Retention and scale**: Excels at short-to-medium-term service health and infrastructure metrics on single nodes, while multi-year retention, cross-cluster federation, and durability usually rely on remote-write archives.
* **Trade-offs**: Tight operational simplicity and predictable scrape latency, with strict care needed around label cardinality so active series do not exhaust head-block RAM.

<div align="center">
  <img src="diagrams/time_series_databases.svg" width="1200" />
</div>

<br>

---

## Search

Search engines index documents into inverted indexes so queries match words, typos, prefixes, facets, and hybrid signals across huge collections in milliseconds. Instead of scanning raw rows or JSON payloads on every lookup, they pre-organize terms and metadata for fast retrieval.

* **Document plus inverted-index model**:
  * **Analysis pipeline**: Incoming text passes through tokenizers, lowercasing, stemming or lemmatization, stop-word rules, and synonym filters before terms enter the index.
  * **Inverted index**: Maps each normalized term to a sorted postings list of matching document IDs (plus positions and frequencies), turning full-text lookups into set intersections and unions.

* **Near-real-time indexing**:
  * **Segments and refreshes**: New documents buffer in memory and append to a durable write-ahead log, then flush into immutable Lucene segments on periodic refreshes so searches see updates quickly without locking the entire index.
  * **Background merges**: Small segments periodically merge into larger ones and purge deleted document markers to reclaim disk space and keep query fan-out bounded.

* **Relevance and scoring**:
  * **Ranking signals**: Matches are scored using term-frequency and inverse-document-frequency weighting (such as BM25), length normalization, field boosts, proximity rules, and learning-to-rank or vector/hybrid reranking where supported.
  * **Filters vs queries**: Exact term, range, and facet filters usually skip scoring and rely on bitsets or caches, keeping high-selectivity constraints cheap.

* **Scaling and secondary-index limits**:
  * **Shards and replicas**: Indices split across primary shards for horizontal capacity and replica shards for read throughput and failover, with coordinating nodes dispatching scatter-gather requests and merging hits.
  * **Not a primary source of truth**: Refresh lag, asynchronous replication, eventual consistency, and lack of multi-document ACID transactions mean your transactional database remains canonical while search stays derived and rebuildable.

### Elasticsearch

* **Storage and engine**: Lucene-based search and analytics engine that stores inverted indexes for text matching alongside columnar values for fast sorting, filtering, and vector search.
* **Querying and ecosystem**: Uses a JSON Query DSL, SQL, and a piped query language (`ES|QL`), and pairs naturally with Kibana for dashboards, logs, and observability.
* **Cluster and scaling model**: Splits data into primary and replica shards managed automatically across nodes, with lifecycle policies that roll over and age out older indices.
* **Operational trade-offs**: Quick to start with dynamic field mapping and fast aggregations, though shard sizing and memory headroom need careful planning as data grows.

### OpenSearch

* **Storage and engine**: Lucene-based search and analytics engine storing replicated shards on disk, supporting full-text search, vector search, and compression to keep storage costs lower.
* **Querying and ecosystem**: Offers the same REST JSON Query DSL, SQL, and a piped processing language (`PPL`) for log exploration, paired with OpenSearch Dashboards and built-in alerting.
* **Cluster and scaling model**: Separates node roles (cluster manager, data, ingest, coordinating) so you can scale each part independently, using state policies to automate archiving and cleanup.
* **Operational trade-offs**: Fits both AWS-native setups and self-hosted clusters well, though some newer features have diverged from Elasticsearch.

### Solr

* **Storage and engine**: Lucene-based search server built around an explicit schema defined up front, supporting full-text, geospatial, and vector search.
* **Querying and ecosystem**: Uses HTTP query parsers and a JSON request API, best known for fast **faceting** (category counts and filters) and rich text analysis.
* **Cluster and scaling model**: Runs in **SolrCloud** mode with Apache ZooKeeper coordinating cluster state, shard routing, and automatic failover.
* **Operational trade-offs**: Great for structured product catalogs and enterprise document search with low memory overhead, while log analytics and monitoring require extra external tools.

<div align="center">
  <img src="diagrams/search_engines.svg" width="1200" />
</div>
