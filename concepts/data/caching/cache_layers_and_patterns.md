# Cache Layers and Patterns

<!--
Covers:
- Cache layers: browser, CDN, reverse proxy, application (in-process), distributed cache, database buffer cache
- Read patterns: cache-aside (lazy loading), read-through
- Write patterns: write-through, write-back (write-behind), write-around
- Refresh-ahead
-->

## Cache Layers

Caches sit at multiple points along a request path. Closer to the user → lower network latency. Closer to the database → fewer repeated reads and lower disk I/O.

### Browser Cache

Stores static assets and cacheable API responses inside the user's browser using HTTP headers (`Cache-Control`, `ETag`, `Last-Modified`).

- **How it works:** The browser checks local freshness before making a network call. On expiration, it can send a conditional request (`If-None-Match` or `If-Modified-Since`) and reuse the cached body if unchanged (`304 Not Modified`).
- **Best for:** JS bundles, CSS, images, fonts, public immutable assets.
- **Watch-outs:** Stale releases after deploys, cache poisoning on shared proxies, sensitive data leaks on shared devices.

### CDN (Content Delivery Network)

Edge servers distributed globally that cache static assets and sometimes cacheable dynamic responses near end users.

- **How it works:** DNS or anycast routes the user to a nearby point of presence (PoP). A cache hit returns directly from the edge. A miss fetches from the origin and optionally stores it based on TTL and surrogate keys.
- **Best for:** Media, downloads, static frontends, regional traffic spikes.
- **Watch-outs:** Purging propagation delays, origin stampedes on mass invalidation, Vary header fragmentation.

### Reverse Proxy Cache

A cache sitting in front of application servers (for example, Varnish, NGINX, or Envoy).

- **How it works:** Intercepts incoming HTTP requests at the edge of the data center or VPC, serves hits without touching app workers, and forwards misses downstream.
- **Best for:** Read-heavy public endpoints, product catalog pages, rate-limited APIs with short TTLs.
- **Watch-outs:** Auth-aware caching bugs (accidentally serving user A's response to user B), cookie noise ruining hit ratios.

### Application (In-Process) Cache

Local memory inside each service instance (for example, Caffeine, Guava, or an in-memory map).

- **How it works:** Reads happen in nanoseconds with zero network hops. Entries expire via TTL, size eviction (LRU, LFU, TinyLFU), or weak/soft references.
- **Best for:** Hot config values, feature flags, immutable reference lookups, ultra-low-latency read paths.
- **Watch-outs:** Memory pressure and GC pauses, no cross-instance sharing, stampedes across pods when TTLs expire together.

### Distributed Cache

A shared, network-attached cache cluster used by many service instances (for example, Redis or Memcached).

- **How it works:** Keys map to shards via consistent hashing or cluster slots. Services read and write over the network, trading a few milliseconds of latency for a higher shared hit rate.
- **Best for:** Session state, user profiles, rate-limit counters, deduplicated query results.
- **Watch-outs:** Serialization overhead, hot keys overloading one shard, network partitions, eviction storms.

### Database Buffer Cache

Memory managed directly by the database engine (for example, PostgreSQL shared buffers or InnoDB buffer pool) to hold recently used disk pages.

- **How it works:** Pages move from disk into RAM on read or write. Dirty pages are flushed asynchronously to WAL and data files via checkpoints.
- **Best for:** Index B-trees, working-set table pages, reducing disk IOPS.
- **Watch-outs:** Large scans evicting hot indexes, competing with OS page cache (double buffering), checkpoint I/O spikes.

### Layer Comparison

| Layer | Location | Typical latency | Scope | Main risk |
| :--- | :--- | :--- | :--- | :--- |
| Browser | Client device | ~0 ms | Single user | Hard-to-invalidate stale assets |
| CDN | Edge PoPs | ~5 to 30 ms | Global / regional | Invalidation lag, origin bursts |
| Reverse proxy | Ingress / VPC | ~1 to 5 ms | Cluster / route | Auth or header cache leaks |
| Application | Service RAM | Sub-microsecond to ~0.1 ms | Single instance | Drift across instances, GC |
| Distributed | Cache cluster | ~0.5 to 3 ms | Multi-service | Hot keys, network failure |
| Database buffer | DB engine RAM | ~0.1 to 1 ms (in-RAM) | DB instance | Working-set eviction |

Rule of thumb for hit ratio across a multi-tier read path:

$$\text{Effective Hit Rate} = 1 - \prod_{i=1}^{n} (1 - h_i)$$

where $h_i$ is the hit rate of layer $i$.

<div align="center">
  <img src="diagrams/cache_layers.svg" width="1200" />
</div>

<br>

---

## Read Patterns

Read patterns define how application code coordinates cache lookups and database fallback on reads.

### Cache-Aside (Lazy Loading)

The application owns both the cache and the database.

- **How it works:** Read cache → on miss, read DB → populate cache → return data.
- **Pros and cons:** Simple to adopt, resilient to cache outages (falls back to DB), only caches requested keys. Downsides include cold-start misses, stale reads without invalidation, and stampedes on hot keys.
- **Best for:** General-purpose read workloads where the app controls key shapes and TTLs.
- **Watch-outs:** Cache stampede (use singleflight/request coalescing, locks, or probabilistic early expiry), race conditions between concurrent writes and deletes.
- **Extra variant:** Can pair with **Refresh-Ahead** on hot keys so reads near TTL expiry serve the current value and trigger an async reload without dropping the fallback path.

### Read-Through Cache

A cache client or proxy sits behind the application and hides database fetches.

- **How it works:** App reads cache → on miss, cache provider loads from DB → stores entry → returns data.
- **Pros and cons:** Cleaner application code and centralized loader logic. Downsides include tighter coupling to the cache library and potential blind spots if another service writes directly to the DB.
- **Best for:** Standardized entity lookups where teams want uniform loading semantics.
- **Watch-outs:** Loader failures turning misses into cascading timeouts, harder debugging of slow DB queries.
- **Extra variant:** Commonly paired with **Refresh-Ahead** inside the cache provider so hot entries refresh in the background before TTL expires.

### Read Pattern Trade-Offs

| Pattern | Read latency | Cold-start / miss impact | Stale read risk | Primary complexity |
| :--- | :--- | :--- | :--- | :--- |
| Cache-Aside (Lazy Loading) | Fast on hit | High (app queries DB + fills cache) | Moderate (needs TTL or invalidation) | Stampedes, write/delete races |
| Read-Through Cache | Fast on hit | High (provider loads DB + fills cache) | Moderate (needs TTL or invalidation) | Provider coupling, loader timeouts |
| Refresh-Ahead | Lowest p99 | Low on hot keys (async reload) | Higher (serves old data during refresh) | Refresh storms, fallback handling |

<div align="center">
  <img src="diagrams/read_patterns.svg" width="1200" />
</div>

<br>

---

## Write Patterns

Write patterns determine when and how updates reach the cache and the database, shaping consistency and durability.

### Write-Through

Writes update the cache synchronously as part of the write path, and the cache (or coordinated layer) writes to the database before returning success.

- **How it works:** App writes through to cache + DB → commit → return.
- **Pros and cons:** Keeps cache warm and aligned with recent writes. Downsides include higher write latency and wasted memory on write-once data.
- **Best for:** Read-after-write consistency needs where write volume is moderate.
- **Watch-outs:** Partial failures if cache and DB updates are not atomic (pair with TTLs, version checks, or CDC invalidation).
- **Extra variant:** **Async DB replication** updates the cache synchronously, then replicates to the database asynchronously to lower write latency at the cost of a durability window and rollback complexity.

### Write-Back (Write-Behind)

Writes hit the cache immediately and flush to the database asynchronously in batches.

- **How it works:** App writes cache → ack → background worker flushes dirty entries to DB.
- **Pros and cons:** Very low write latency, absorbs traffic bursts, coalesces repeated updates to the same key.
- **Failure modes:** Data loss if the cache node crashes before flushing, replication lag causing stale DB reads, queue backlog under sustained writes.
- **Best for:** High-churn counters, telemetry buffers, or mutable state where brief loss is acceptable.
- **Watch-outs:** Durability requirements, idempotent flush retries, backpressure when DB lags.

### Write-Around

Writes bypass the cache and go straight to the database; the cache only fills on subsequent reads.

- **How it works:** App writes DB → later read misses cache → loads from DB into cache.
- **Pros and cons:** Avoids polluting cache memory with rarely read writes.
- **Watch-outs:** First reads after a write pay miss latency; if stale entries already exist in the cache, you must still invalidate or delete them on write.
- **Best for:** Append-heavy logs, audit trails, large blobs, or cold historical records.
- **Extra variant:** **With invalidation** evicts any existing cache key on updates so old entries cannot serve stale data before the next read reloads.

### Write-Invalidate (Cache-Aside Writes)

Writes go to the database first, and the application deletes or invalidates the stale cache entry instead of updating it in place.

- **How it works:** App writes DB → delete cache key → next read misses and reloads fresh data.
- **Pros and cons:** Avoids writing values that may never be read again, and prevents race-condition overwrites from stale writers. Downsides include an extra miss after writes.
- **Best for:** Most Cache-Aside systems where reads are bursty or multi-field objects are expensive to rebuild.
- **Watch-outs:** Double-delete timing races under concurrent writes, failed cache deletes leaving stale entries until TTL expiry.

### Write Pattern Trade-Offs

| Pattern | Write latency | Read-after-write freshness | Data loss risk | Primary complexity |
| :--- | :--- | :--- | :--- | :--- |
| Write-through | Higher (sync two-way, lower with async DB) | High (if coordinated) | Low (moderate with async DB) | Partial write recovery, rollbacks |
| Write-back | Lowest (async) | High on same cache | Higher before flush | Crash recovery, backpressure |
| Write-around | DB-bound | Low unless invalidated | Low (DB is source) | Stale key eviction |
| Write-invalidate | DB-bound + delete | Reloads on next read | Low (DB is source) | Delete races, failed evictions |

<div align="center">
  <img src="diagrams/write_patterns.svg" width="1200" />
</div>

<br>

---

## Refresh-Ahead

Proactively reloads a cache entry before its TTL expires based on predicted access.

- **How it works:** When a read hits an entry nearing expiration (for example, remaining TTL below a threshold), the system serves the current value and triggers an async refresh from the database.
- **When to use:** High-traffic keys with predictable read patterns and expensive queries where an occasional miss hurts p99 latency.
- **When to avoid:** Sparse or unpredictable keys (wastes DB load refreshing unused items), strict real-time consistency requirements where background lag is unacceptable.
- **Watch-outs:** Background refresh storms if many keys share the same TTL (add jitter), keeping a fallback if the async reload fails.

<div align="center">
  <img src="diagrams/refresh_ahead.svg" width="1200" />
</div>
