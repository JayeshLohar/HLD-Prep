# Key-value, document, wide-column

Operational NoSQL databases trade rigid relational schemas and ad-hoc joins for predictable routing, horizontal scale, or low-latency access shapes. Each family centers on a different unit of storage and lookup.

## Key-value

Key-value stores are the simplest operational NoSQL family. Each record pairs a `key` with a value that the storage engine treats as an opaque blob (`GET`, `PUT`, `DELETE`). Unlike relational or document engines, they do not expose joins or a query language that inspects fields inside the value.

* **Core model and access patterns**:
  * **Single-key routing**: Reads and writes target one key directly (typically O(1) in memory or a single partition lookup on disk), making latency predictable when you already know the identifier.
  * **Atomic mutations and TTLs**: Many engines support atomic increments, compare-and-swap writes, and per-key expiration (`TTL`) so ephemeral records clean themselves up without background sweeps.
  * **Limited multi-key queries**: Searching across multiple keys, computing sums/averages, or joining tables is usually not supported or very slow → your app has to fetch separate keys and combine them, duplicate data under extra keys, or keep a separate search or index store.

* **Typical uses**:
  * **Sessions and auth state**: Fast expiration and direct `session_id` lookups with minimal schema overhead.
  * **Profiles and shopping carts**: Document-like blobs or hashes keyed by `customer_id` where reads and writes stay scoped to one account.
  * **Counters and rate limits**: Atomic increments or sliding-window buckets with short TTLs.
  * **Feature flags**: Small, frequently read config keys pushed or cached close to application instances.

* **Watch-outs**:
  * **Hot keys**: One viral account, product, or config key can saturate a single shard's CPU or network link even when cluster-wide averages look healthy.
  * **Client-side scanning**: Stuffing related fields inside values and pulling thousands of keys to filter in memory defeats key-value routing.

### Redis

* **Storage and speed**: Lives primarily in RAM for sub-millisecond reads and writes, supporting rich structures (hashes, sorted sets, streams, bitmaps, hyperloglogs) beyond plain strings.
* **Durability**: Optional on disk via `RDB` point-in-time snapshots and `AOF` append-only logs (or hybrid persistence), so crashes or asynchronous replica failovers can still drop recent writes.
* **Scaling and routing**: Uses primary-replica groups plus Redis Cluster hash slots (16,384 slots via `CRC16(key) mod 16384`), where clients use slot maps and handle `-MOVED` or `-ASK` redirects during rebalancing.
* **Multi-key rules and limits**: Multi-key commands, Lua scripts, and transactions require keys to share a slot via hash tags (`{user:42}`), and big keys still sit on one primary regardless of cluster size.
* **Eviction and memory safety**: Needs explicit `maxmemory` policies (`LRU`, `LFU`, volatile TTL) and headroom during `BGSAVE` or slot migrations so forks and resharding do not trigger OOM kills.

### DynamoDB

* **Storage and speed**: Fully managed key-value and document service with automatic partitioning by partition key (plus an optional sort key for range ordering within a partition) and cross-AZ durability.
* **Consistency and transactions**: Separates read choices into eventually consistent reads (cheaper, faster, served from replicas) or strongly consistent reads (routed to the leader, not supported on GSIs), alongside multi-item ACID transactions.
* **Scaling and partitioning**: Splits partitions and manages underlying nodes automatically as data and throughput grow, though skewed partition keys or bursty access patterns still trigger throttling.
* **Indexes and change streams**: Uses Local Secondary Indexes (same partition key, alternate sort key) and Global Secondary Indexes (asynchronous replication to separate partitions), paired with DynamoDB Streams for event-driven consumers.
* **Acceleration layer**: `DAX` adds in-memory read caching for microsecond lookups on eventually consistent reads, while direct table writes bypass cache invalidation.

### Riak

* **Storage and speed**: Dynamo-style peer-to-peer ring using consistent hashing, sloppy quorums, and hinted handoff so writes can keep landing during node outages.
* **Consistency**: Tunable per request with read and write quorums (`R`, `W`, `N`) and per-bucket replication settings instead of forcing a single cluster-wide mode.
* **Conflict handling**: Concurrent edits on disconnected replicas surface as siblings tracked via vector clocks or dotted version vectors rather than a single leader lock.
* **Anti-entropy and recovery**: Uses active anti-entropy (Merkle trees) and read repair to heal divergent replicas after partitions or hinted-handoff replays.
* **Operational trade-offs**: High write availability comes with sibling-merge complexity in client code and careful capacity planning around compaction and ring transfers.

<div align="center">
  <img src="diagrams/key_value_stores.svg" width="1200" />
</div>

<br>

---

## Document

Document databases store self-contained, JSON-like records (such as BSON or JSON) where a single record can hold nested objects, arrays, and slightly different fields than neighboring records. Instead of splitting one entity across many normalized tables, you keep related data together in one document.

* **Document model and schema flexibility**:
  * **Object-shaped records**: Documents map closely to application structs or JSON payloads, cutting down translation code when product shapes change.
  * **Controlled flexibility**: Flexible schema does not mean unvalidated chaos → schema rules, required fields, and index conventions still protect data quality.

* **Querying and indexes**:
  * **Rich predicates and pipelines**: Engines support filtering on top-level fields, nested paths, array elements, ranges, text, geo coordinates, and multi-stage aggregation pipelines.
  * **Secondary indexes**: Indexes speed up lookups outside the primary `_id` or key, though each extra index increases write amplification and RAM usage.

* **When they fit vs when they do not**:
  * **Good fit**: Product catalogs, CMS articles, event payloads, and customer profiles where fields vary or nest naturally.
  * **Poor fit**: Heavy many-to-many relationships, frequent ad-hoc relational joins, or strict cross-entity constraints under high write concurrency.

* **Watch-outs**:
  * **Unbounded arrays**: Appending without limits can hit document size caps, cause rewrites on disk, or bloat working sets.
  * **Accidental scatter-gather**: Queries missing the shard key force routers to fan out across every shard and merge results in memory.

### MongoDB

* **Replica sets**: A group of `mongod` processes holding the same dataset, with one primary handling writes and secondaries replicating the oplog for automatic Raft-style failover, read scaling, or dedicated analytics/backup roles.
* **Sharding**: Collection-level horizontal scaling across shards (each a replica set) using a shard key in ranged or hashed chunks, routed through `mongos` with metadata in a config server replica set or embedded config shard.
* **Routing and zones**: Queries including the shard key or compound prefix target specific shards, while zones pin shard-key ranges to hardware or regions for data locality.
* **Resharding and balance**: Background balancers and chunk splits keep distribution even, and online resharding or collection movement lets teams refine shard keys or relocate data with less downtime.
* **Transactions**: Single-document writes are atomic natively, and multi-document ACID transactions work across collections and shards on WiredTiger with tunable read/write concerns, though cross-shard transactions add coordination overhead.

### Couchbase

* **Architecture**: Combines a memory-first key-value and document engine with buckets, scopes, and collections for tenant and workload isolation.
* **Multidimensional scaling**: Separates data, index, query, search, and eventing services onto distinct node groups so heavy indexing or queries do not starve core KV reads and writes.
* **Intra-cluster replication and durability**: Partitions data across vBuckets with replica copies and Database Change Protocol streams, using configurable durability checks so writes survive node loss.
* **Indexing and querying**: Uses Global Secondary Indexes (GSI) and SQL++-style querying (N1QL) so apps can run relational-feeling filters and joins without forcing every lookup to be a raw key fetch.
* **XDCR**: Cross-datacenter replication streams filtered or full bucket changes to remote clusters for active-active, active-passive, or geo-distributed topologies.

<div align="center">
  <img src="diagrams/document.svg" width="1200" />
</div>

<br>

---

## Wide-column

Wide-column stores organize data into tables where rows are grouped by a partition key, sorted physically on disk by clustering keys, and stored with sparse columns so different rows can carry different attributes without wasting space.

* **Data model**:
  * **Partition key**: Determines which node or range owns the row and keeps related records co-located for fast single-partition lookups.
  * **Clustering keys**: Define the on-disk sort order inside a partition, turning prefix scans and time-range slices (such as orders for `customer_id = 42` in December) into sequential reads.
  * **Sparse columns**: Rows only store columns that have values, so optional attributes do not leave empty fixed-width slots across the table.

* **Write path overview**:
  * **Commit log (WAL) and memtable**: Incoming writes first append to a durable commit log for crash recovery, then insert into an in-memory `memtable` for fast absorption.
  * **Flush and compaction**: Once the `memtable` fills, it flushes to immutable on-disk SSTables (or HFiles), and background compaction merges files, reclaims space, and drops expired tombstones.

* **Query-first table design**:
  * **Model around reads**: Ad-hoc filtering or joins across partitions are expensive, so schemas are designed directly around known access patterns.
  * **Denormalization and duplication**: Teams routinely write the same event or entity into multiple tables keyed by different queries (such as `orders_by_customer` and `orders_by_date`) rather than relying on secondary indexes.

* **Watch-outs**:
  * **Unbounded partitions**: Keys like `sensor_id` without a time bucket grow partitions indefinitely → heavy compactions, memory pressure, and high read amplification.
  * **Wide-row fan-out**: Scanning huge clustering ranges without tight bounds stalls tail latency and ties up worker threads.

### Cassandra

* **Topology and consistency**: Masterless peer-to-peer ring using gossip and virtual nodes where callers choose per-query consistency levels (`ONE`, `QUORUM`, `LOCAL_QUORUM`, `ALL`) to trade tail latency against staleness.
* **Quorum math and DC isolation**: `LOCAL_QUORUM` stays inside one datacenter for low latency, while `R + W > N` gives stronger overlap across replicas when reads and writes align.
* **Hinted handoff**: Temporarily saves missed writes on the coordinator when a replica is down and replays them on recovery (subject to the configured hint window).
* **Read repair and anti-entropy**: Reconciles mismatches on read paths and uses Merkle-tree repairs (`nodetool repair`) before `gc_grace_seconds` expires so deleted tombstones do not resurrect.

### HBase

* **Storage and serving**: Splits tables into ordered regions served by region servers over HDFS, with HMaster and ZooKeeper coordinating assignments and liveness.
* **MemStore, WAL, and BlockCache**: Writes hit the WAL and per-column-family `MemStore`, flush to `HFiles`, and read back through on-heap or off-heap block caches.
* **Consistency model**: Delivers strongly consistent single-row reads and writes anchored to the active region leader.
* **Failover and locality**: Node crashes trigger region reassignment, leaving data temporarily remote on HDFS until major compaction restores locality.

### Bigtable

* **Storage and serving**: Separates compute and storage across ordered tablets backed by distributed storage, so nodes do not pin local disks to specific ranges.
* **Consistency model**: Provides strongly consistent single-row mutations, atomic read-modify-write operations, and predictable low-latency range scans.
* **Scaling and operations**: Splits or merges tablets automatically under load and scales throughput by adding cluster nodes without manual resharding.
* **Workload fit**: Excels at high-throughput time series, telemetry, analytics ingestion, and graph/ML feature lookups with tight row-key design.

<div align="center">
  <img src="diagrams/wide_column.svg" width="1200" />
</div>