# Distributed Cache and Redis

<!--
Covers:
- Distributed cache partitioning: consistent hashing
- Redis: data structures (strings, hashes, lists, sets, sorted sets, streams, HyperLogLog, bitmaps, geo), persistence (RDB vs AOF), replication, Sentinel, Cluster, pub/sub, Lua scripts, pipelining
- Memcached vs Redis
-->

## Distributed Cache Partitioning

When a dataset is too big for one cache server, you split keys across multiple nodes so memory, network bandwidth, and throughput scale together.

### Consistent Hashing

Instead of `hash(key) % N` (which remaps most keys whenever a node is added or removed), consistent hashing places both cache nodes and keys onto a circular hash ring.

- **How it works:** Hash node IDs and keys onto the ring → walk clockwise to find the owner node → adding or removing a node only moves keys on that arc.
- **Virtual nodes (vnodes):** Give each physical node multiple points on the ring → evens out RAM and traffic, especially across mixed machine sizes.
- **Pros:** Minimal key churn during scale-out or scale-in; straightforward client or proxy routing.
- **Cons:** Does not fix hot keys by itself; skewed traffic can still overwhelm one node.
- **Watch-outs:** Neighboring nodes absorb extra load on a crash (pair with replicas or read fallbacks), and clients need consistent ring state during updates.

### Partitioning Alternatives

- **Hash slots (fixed buckets):** Pre-divide the keyspace into a fixed set of slots (for example, 16,384 in Redis Cluster) and assign ranges to primaries.
  - **How it works:** Compute `slot = CRC16(key) % 16384` → look up the owning primary → reshard by migrating slot ranges in batches.
  - **Pros:** Predictable migrations, explicit ownership tracking, and easier live rebalancing.
  - **Cons:** Extra cluster metadata/gossip overhead; multi-key operations need co-located slots (such as hash tags).
  - **Best for:** Managed distributed clusters with built-in failover and controlled resharding.
  - **Watch-outs:** Uneven hash-tag usage can accidentally pin too many keys to one shard.
- **Range / directory partitioning:** Route keys by prefix/ID range or through a routing/lookup table.
  - **How it works:** Check a key range or directory map → forward to the pinned shard → update mapping on splits.
  - **Pros:** Supports range scans or VIP tenant pinning with clear isolation.
  - **Cons:** Extra routing hop or metadata service; prone to skew if traffic clusters in one range.
  - **Best for:** Multi-tenant isolation, regulatory/data-residency pinning, or ordered lookups.
  - **Watch-outs:** Routing table outages or stale client maps cause misrouted reads and cache misses.

### Practical Extras (Worth Knowing)

- **Replica placement:** Decide whether replicas sit on the next clockwise nodes (ring) or in separate availability zones (AZ-aware placement) so a single rack/AZ loss does not wipe out both primary and replica.
- **Split-brain / topology flaps:** Brief network partitions can cause clients to disagree on node ownership; use generation epochs or cluster-bus quorum checks before accepting writes.

<div align="center">
  <img src="diagrams/distributed_cache_partitioning.svg" width="1200" />
</div>

<br>

---

## Redis Core (Data, Durability, Topology & Execution)

Sub-millisecond in-memory data store with optional disk persistence, native structures, and atomic server-side operations.

### Data Structures

- **Strings:** Binary-safe values up to 512 MB → JSON/protobuf blobs, atomic counters (`INCR`/`DECR`), lock flags (`SET NX PX`).
- **Hashes:** Field-value maps under one key → user profiles or records with partial field updates.
- **Lists:** Ordered sequences (quicklists) → feeds, recent activity, bounded queues (`LPUSH`/`RPOP`, `BLPOP`).
- **Sets:** Unordered unique strings → tags, membership checks (`SISMEMBER`), intersections/unions.
- **Sorted sets (ZSET):** Unique members scored by floats → leaderboards, priority queues, sliding-window rate limiters.
- **Streams:** Append-only logs with IDs and consumer groups → event pipelines, audit trails, ack-based workers.
- **HyperLogLog:** Cardinality estimator (~12 KB per key, ~0.81% error) → unique visitor counts without storing raw IDs.
- **Bitmaps:** Bit-level flags on strings → compact DAU masks, feature toggles, presence checks.
- **Geo:** Spatial index on sorted sets → nearby driver/store queries and radius searches.

### Persistence: RDB vs AOF

| Aspect | RDB (Snapshots) | AOF (Append-Only File) |
| :--- | :--- | :--- |
| How it works | Forks and dumps a compact binary snapshot | Appends every write command to a log on disk |
| Recovery speed | Faster (binary load) | Slower (replays command log) |
| Data loss window | Larger (since last snapshot) | Smaller (`everysec` → ~1s; `always` → near 0) |
| File size & I/O | Smaller, periodic fork spikes | Larger, compacted via AOF rewrite |
| Best for | Backups, fast restarts, cold copies | Tighter durability (often paired with RDB) |

### Replication, Sentinel, and Cluster

These three solve **data copies**, **automatic failover**, and **horizontal scaling** in Redis.

- **Replication:** Keeps read-only copies of a primary node in sync (asynchronously by default).
  - **Use:** Offload read traffic, keep warm failover targets ready, and reduce single-node read bottlenecks.
  - **Watch-outs:** Lag can serve stale reads or lose recent writes if a failover happens mid-flight.
- **Sentinel:** An external watcher group (typically 3+ instances) for non-clustered primary-replica setups.
  - **Use:** Detect primary outages, agree on quorum, promote a replica, and tell clients the new primary address.
  - **Watch-outs:** Does not shard data; still requires proper quorum/placement to avoid split-brain or lost failovers.
- **Cluster:** Shards keys across multiple primaries (using 16,384 hash slots) with built-in replica failover.
  - **Use:** Scale both RAM and write throughput past one machine while keeping automatic failover.
  - **Watch-outs:** Multi-key operations/transactions need keys in the same slot (for example, hash tags like `{user:42}`).

### Execution & Messaging Primitives

These control **how messages are delivered**, **how logic runs atomically**, and **how network round trips are batched**.

- **Pub/Sub:** Fire-and-forget broadcast channels to connected subscribers.
  - **Use:** Live UI updates, cache-invalidation fan-out, and ephemeral notifications.
  - **Watch-outs:** No persistence or replay history; slow or disconnected subscribers miss messages.
- **Lua scripts:** Server-side scripts executed atomically inside Redis.
  - **Use:** Check-and-set locks, rate-limiter token checks, and multi-step updates without race conditions or extra round trips.
  - **Watch-outs:** Long or heavy scripts block the main command loop for everyone.
- **Pipelining:** Sends multiple commands over one TCP connection without waiting for each reply one by one.
  - **Use:** Boost throughput and cut round-trip overhead on high-latency links or bulk reads/writes.
  - **Watch-outs:** Oversized batches increase memory buffering and delay later commands.
<div align="center">
  <img src="diagrams/redis_core.svg" width="1200" />
</div>

<br>

---

## Redis Ops, Internals & Design Recipes

The day-to-day guardrails that keep Redis healthy in production: staying inside RAM limits, avoiding sudden latency spikes, handling locks safely, locking down access, and reusing proven patterns.

### Memory Management & Eviction Scopes

- **How it works:** When Redis hits `maxmemory`, it decides *which* keys can be dropped (scope) and *how* to pick them (policy).
- **Scopes:** `noeviction` (reject writes with errors when full), `volatile-*` (only drop keys that have a TTL), and `allkeys-*` (drop any key).
- **Approximated LRU/LFU:** Instead of maintaining one giant exact linked list, Redis samples a few keys (`maxmemory-samples`) to save RAM while staying close to exact eviction; LFU also fades old hits over time (`lfu-decay-time`).
- **Fragmentation & lazy frees:** Uses `jemalloc`, can temporarily use extra RAM during `fork()` snapshots (copy-on-write), and provides `UNLINK` so deleting huge keys happens in the background instead of freezing traffic.

### Threading & Operational Traps

- **Main loop vs. background work:** Commands still execute one at a time on the main loop (which keeps operations atomic with zero lock contention), while helper threads handle disk `fsync`, background frees, and optional `io-threads` for socket reads/writes.
- **p99 killers to watch out for:** `KEYS *`, fetching huge hashes/sets all at once (`HGETALL`, `SMEMBERS`), and slow Lua scripts. Use `SCAN`, paged slices, and `SLOWLOG` to catch them early.

### Transactions, Locking & Failure Semantics

- **Transactions (`MULTI`/`EXEC`/`WATCH`):** Optimistic locking where you watch keys and batch commands. Watch-out: unlike SQL databases, Redis does not roll back earlier commands if something goes wrong mid-batch.
- **Distributed locks:** Grab a lock with `SET key val NX PX ttl`, and release it using a Lua script that checks the owner token first so a slow worker never deletes someone else's lock.
- **Durability vs. split-brain:** Because replication is usually async, a failover can drop very recent writes; `WAIT` and `min-replicas-to-write` trade speed and availability for stronger safety.

### Security & Modern Capabilities (Redis 8+)

- **Security:** ACLs (fine-grained user rules per command/key), TLS encryption, protected mode, and blocking or renaming dangerous admin commands.
- **Modern built-in types:** JSON (update nested fields directly), Time Series, probabilistic filters (Bloom, Count-Min Sketch, Top-K, t-digest), Query Engine, and Vector sets for AI/RAG lookups.

### Classic System Design Recipes

- **Rate limiting:** Fixed window (`INCR` + `EXPIRE`), sliding window (`ZSET` timestamps), or token bucket via Lua.
- **Idempotency / deduplication:** Short-TTL `SET NX` keys so retried requests do not double-charge or double-process.
- **Cache-aside + singleflight + jittered TTL:** Go-to read flow to keep databases safe from stampedes and synchronized expirations.

<div align="center">
  <img src="diagrams/redis_ops_internals_recipes.svg" width="1200" />
</div>

<br>

---

## Memcached vs Redis

Both are fast in-memory stores, but they start from different philosophies: **Memcached** is a focused, ephemeral key-value cache, while **Redis** is a broader data-structure store that can also act as a cache, queue, lock coordinator, or lightweight database.

### Side-by-Side Comparison

| Dimension | Memcached | Redis |
| :--- | :--- | :--- |
| Data model | Plain key-value strings/blobs (default max value ~1 MB; keys up to 250 bytes) | Rich types (strings up to 512 MB, hashes, sets, ZSETs, streams, HLL, bitmaps, geo, plus Redis 8 models) |
| Threading & scaling | Multi-threaded worker model per node | Single-threaded command loop (with background threads and I/O threading); scales horizontally via Cluster |
| Persistence | None (ephemeral RAM only; restarts wipe data) | Optional RDB snapshots, AOF logs, or both |
| Replication & HA | Client-side consistent hashing; no built-in replication | Native primary-replica replication, Sentinel, and Cluster failover |
| Memory management | Slab allocator (lower per-key overhead for small uniform items; slab-scoped LRU) | `jemalloc` + configurable scopes (`noeviction`, `volatile-*`, `allkeys-*`) and sampled LRU/LFU |
| Best fit | Pure, high-throughput, simple object caching | Caching plus counters, leaderboards, locks, queues, rate limits, and warm state |

### Practical Trade-Offs

- **Memcached**
  - **Pros:** Very low operational complexity, predictable memory layout for uniform blobs, and strong multi-core handling on a single process.
  - **Cons:** No persistence, no native replication, and no server-side mutations (updating one field means pulling, decoding, editing, and writing back the whole blob).
  - **Watch-outs:** Slab-class mismatch can waste memory (internal fragmentation), and a restart or deploy creates a cold cache that can hammer your DB.
- **Redis**
  - **Pros:** Atomic server-side operations, rich structures, optional durability, and built-in HA/sharding.
  - **Cons:** More knobs to tune, slightly higher metadata overhead on tiny keys, and potential latency spikes if persistence forks or slow commands slip in.
  - **Watch-outs:** Do not treat async-replicated Redis as a strongly consistent primary DB without understanding failover write loss; also check licensing/managed-service constraints for your deployment model.

### Extra Real-World Angles

- **Network dwarfs raw CPU:** For typical sub-KB web workloads, network round trips usually dominate over the small throughput gap between the two—cutting extra client round trips (via hashes, Lua, or pipelines) often matters more than raw engine speed.
- **Cold-start blast radius:** Losing cache on every deploy hurts less with small read-through caches, but for heavy analytical or session workloads, Redis persistence/warm standbys or staged cache warming soften the hit.

<div align="center">
  <img src="diagrams/memcached_vs_redis.svg" width="1200" />
</div>
