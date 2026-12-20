# Database types and models

<!--
Covers:
- RDBMS vs NoSQL and when to choose which
- Data models: relational, document, key-value, wide-column, graph, time-series, vector
- Schema-on-write vs schema-on-read
-->

Choosing a database is really about **which access patterns, consistency guarantees, and scaling shapes you want to optimize for** and which trade-offs you are willing to own.

## RDBMS vs NoSQL and when to choose which

Relational databases (RDBMS) store data in structured tables with foreign keys and SQL; NoSQL covers several non-relational storage models built for horizontal scale, flexible records, or specialized lookups.

| Dimension | RDBMS | NoSQL |
| :--- | :--- | :--- |
| Data organization | Normalized tables, rows, columns, foreign keys | Documents, key-value pairs, wide-column families, graphs, time-series, vectors |
| Transactions | Strong ACID across tables and rows | Varies: item/partition ACID, tunable consistency, or eventual consistency |
| Querying | Ad-hoc SQL joins, aggregations, constraints | Targeted key/prefix lookups, scans, or model-specific traversals |
| Scaling style | Vertical first; read replicas, sharding, or distributed SQL | Often partitioned horizontally from day one (trade-offs on cross-shard joins) |
| Examples | PostgreSQL, MySQL, CockroachDB / Spanner | MongoDB, DynamoDB, Cassandra, Neo4j, Timescale/ClickHouse, Qdrant/pgvector |

- **When to choose RDBMS:**
  - **How it works:** Enforce types, uniqueness, and foreign-key rules inside the engine → query with joins and transactions → scale reads with replicas or move to distributed SQL if writes outgrow one node.
  - **Pros:** Strong correctness guarantees, expressive ad-hoc queries, fewer application-side sync bugs.
  - **Cons:** Cross-shard joins and resharding get painful; heavy analytics can starve OLTP traffic without isolation.
  - **Watch-outs:** Do not assume SQL cannot scale, because most apps never outgrow a well-indexed primary + replicas + partitioning.
- **When to choose NoSQL:**
  - **How it works:** Model tables/collections around known access keys or specialized indexes → partition across nodes → trade broad query flexibility for predictable latency or throughput.
  - **Pros:** Great fit for nested/varying payloads, high-volume ingestion, or specialized lookups.
  - **Cons:** Duplicating data across access patterns introduces drift risk; multi-record atomic updates are often harder.
  - **Watch-outs:** Modeling NoSQL before listing queries usually leads to table scans or hot partitions.
- **Practical addition (Polyglot / system of record):** Keep one clear **system of record** (often RDBMS) and feed search, cache, analytical, or vector stores asynchronously, with idempotent consumers and reconciliation checks.

<div align="center">
  <img src="diagrams/rdbms_vs_nosql.svg" width="1200" />
</div>
  
<br>

---

## Data models

- **Relational:** Normalized tables connected by keys with strict constraints.
  - **How it works:** Split entities into tables → join on keys at query time → protect invariants with ACID transactions.
  - **Best for:** Orders, ledgers, billing, inventory, auth, and relational reporting.
  - **Watch-outs:** Deep join chains on huge tables and lock contention on hot rows.
- **Document:** Self-describing records (usually JSON/BSON) grouped in collections.
  - **How it works:** Embed related sub-objects in one document → read/write the aggregate in one hop → index selected fields.
  - **Pros:** Fast single-record reads and flexible evolving attributes.
  - **Cons:** Cross-document transactions and unbounded arrays degrade performance.
  - **Watch-outs:** Over-embedding duplicated data turns simple edits into multi-collection fan-outs.
- **Key-value:** Opaque values keyed by a primary lookup identifier.
  - **How it works:** Partition by key → read/write values in O(1)-style hops → rely on TTLs or external indexes for secondary queries.
  - **Best for:** Sessions, feature flags, carts, rate-limit counters, and caches.
  - **Watch-outs:** No native relational or range filtering inside values without extra layers.
- **Wide-column:** Partitioned row keys with sorted clustering columns and column families.
  - **How it works:** Group rows by partition key on a node → sort clustering columns on disk → serve fast range slices inside a partition.
  - **Pros:** High write throughput and predictable time-ordered scans per entity.
  - **Cons:** Weak fit for ad-hoc filtering or unpredictable joins.
  - **Watch-outs:** Oversized partitions cause compaction stalls and memory pressure.
- **Graph:** Nodes (entities) and edges (typed relationships) as first-class structures.
  - **How it works:** Store adjacency links directly on nodes/edges → traverse multi-hop neighborhoods without repeated join tables.
  - **Best for:** Fraud rings, permissions/IAM graphs, recommendations, and lineage.
  - **Watch-outs:** Partitioning massive "super-nodes" across a cluster is hard.
- **Time-series:** Append-mostly measurements stamped with time plus tags/series IDs.
  - **How it works:** Bucket events by time windows → compress columnar/delta blocks → roll up into downsampled retention tiers.
  - **Pros:** Strong compression and fast window aggregations.
  - **Cons:** Late backfills and high-cardinality tag spikes bloat indexes.
  - **Watch-outs:** Unbounded labels (like raw request IDs) can exhaust memory.
- **Vector:** Dense embeddings indexed for approximate nearest-neighbor (ANN) similarity search.
  - **How it works:** Encode items into vectors → build graph/quantized indexes (e.g., HNSW, IVF-PQ) → filter metadata and rank by distance.
  - **Best for:** Semantic search, RAG retrieval, deduplication, and visual/audio matching.
  - **Watch-outs:** Recall vs latency vs RAM trade-offs, drift on model updates, and keeping vectors synced with source records.

- **Practical addition (Columnar / analytical):** Worth remembering alongside these: column stores (like ClickHouse or Snowflake) group values by column for fast OLAP scans, whereas row stores optimize point reads/updates.
  - **How it works:** Store each column's values contiguously in blocks/micro-partitions → apply dictionary/RLE/delta compression per column → use min/max zone maps, bloom/skip indexes, and vectorized execution to prune skipped data and aggregate in CPU cache.
  - **Pros:** High compression ratios, fast `GROUP BY`/window scans across billions of rows, and cheap storage for historical data.
  - **Cons:** Row-level `UPDATE`/`DELETE` and high-QPS single-key lookups are slow or awkward (often handled via merges, tombstones, or replacing-merge engines).
  - **Watch-outs:** Wide `SELECT *` queries defeat columnar pruning, bad sort/partition keys cause massive scans, and tiny frequent writes create small-file or merge-amplification overhead.

<div align="center">
  <img src="diagrams/data_models.svg" width="1200" />
</div>
  
<br>

---

## Schema-on-write vs schema-on-read

Think of this as **deciding when to clean up the mess**: before data enters the store, or only when someone actually queries it.

- **Schema-on-write:** You lock in the table structure upfront and validate every record as it arrives.
  - **How it works:** Data comes in → database checks types, required fields, and constraints → writes clean, typed rows.
  - **Pros:** Catches bad payloads early; smaller storage and faster, more predictable reads.
  - **Cons:** Changing columns, running migrations, or backfilling history takes more planning.
  - **Watch-outs:** If upstream producers change fields without versioning, strict checks can drop events or pile up dead-letter queues.
- **Schema-on-read:** You dump raw or semi-structured data in first and figure out its shape at query time.
  - **How it works:** Land JSON, logs, or Parquet files fast → pick and cast columns when a query or job runs → handle missing or mixed fields on the fly.
  - **Pros:** Great when sources are messy or evolving; easy to re-run old data with new parsing logic.
  - **Cons:** Silent type mismatches, duplicate field names, and heavier compute costs on every read.
  - **Watch-outs:** Without basic contracts or quality checks, "flexible schema" turns into a swamp nobody trusts.
- **Easy rule of thumb:** Use **schema-on-write** for money, orders, and core app state; use **schema-on-read** for raw intake buckets and early exploration, then promote clean, versioned tables once the shape settles.

<div align="center">
  <img src="diagrams/schema_on_write_vs_schema_on_read.svg" width="1200" />
</div>
