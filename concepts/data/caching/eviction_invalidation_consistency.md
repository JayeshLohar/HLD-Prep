# Eviction, Invalidation, and Consistency

<!--
Covers:
- Eviction policies: LRU, LFU, FIFO, MRU, Random, TTL-based, ARC
- Cache invalidation strategies
- Cache consistency with the database
- Cache warming
-->

## Eviction Policies

Eviction policies choose which entry to drop when the cache runs out of space. The right choice depends on access patterns, memory limits, and how fast workloads shift.

### LRU (Least Recently Used)

Drops the entry that has not been read or written for the longest time.

- **How it works:** Tracks access order using a hash map plus doubly linked list (or approximate sampling like Redis). On every hit, the item moves to the front.
- **Pros and cons:** Works well for temporal locality and shifting hot sets. Weak against scan pollution where a one-time batch read wipes out hot keys.
- **Best for:** General-purpose caches, session lookups, user profiles.
- **Watch-outs:** Lock contention on frequent reads if not sharded or approximated.

### LFU (Least Frequently Used)

Drops the entry with the lowest access count.

- **How it works:** Maintains per-key hit counts (often with aging or decay so old hits do not stay pinned forever).
- **Pros and cons:** Keeps long-lived hot items safe from brief scans. Slow to adapt when traffic shifts to new keys.
- **Best for:** Catalog items, popular media, steady heavy-hitter keys.
- **Watch-outs:** Old favorites staying stuck in memory without decay or frequency halving.

### FIFO (First-In, First-Out)

Drops the oldest inserted entry regardless of recent reads.

- **How it works:** Uses a simple queue. New keys enter at the back, and evictions come from the front.
- **Pros and cons:** Very low overhead and easy to reason about. Ignores popularity, so active keys get evicted early.
- **Best for:** Short-lived queues, bounded event buffers, simple caches.
- **Watch-outs:** Poor hit ratios on skewed read workloads.

### MRU (Most Recently Used)

Drops the entry that was used most recently.

- **How it works:** Evicts from the newest end of the access order instead of the oldest.
- **Pros and cons:** Helps when older items are more likely to be reused than the latest one. Unintuitive for typical web traffic.
- **Best for:** Cyclic scans or large range reads where the newest item is least likely to repeat soon.
- **Watch-outs:** High miss rates on standard recency-driven APIs.

### Random

Picks a random key to evict when space is needed.

- **How it works:** Samples keys without maintaining order queues or hit counters.
- **Pros and cons:** Minimal memory and CPU overhead, no starvation bugs. Lower hit rates on strongly skewed sets.
- **Best for:** Huge distributed caches, uniform access distributions, baseline comparisons.
- **Watch-outs:** Occasional eviction of a very hot key during tight memory windows.

### TTL-Based (Time-To-Live)

Drops entries after a fixed lifetime, often paired with a size-based policy as a safety net.

- **How it works:** Each key carries an expiration time. Expired keys are skipped on read, cleaned lazily, or swept in background batches.
- **Pros and cons:** Bounds staleness automatically and frees space from dead keys. Fixed TTLs can still cause stampedes or premature misses.
- **Best for:** Auth tokens, rate-limit windows, quotes, time-bound feeds.
- **Watch-outs:** Synced expirations causing thundering herds (add jitter).

### ARC (Adaptive Replacement Cache)

Balances recency and frequency dynamically using two live caches and two ghost lists (key names only, no values), with `T1 + T2 = capacity c` and a target size knob `p` for `T1`.

- **Lists:** `T1` (live recent, seen once) → `T2` (live frequent, seen 2+ times) → `B1` (ghost keys evicted from `T1`) → `B2` (ghost keys evicted from `T2`).
- **How it works (flow):**
  - Hit in `T1` → promote to `T2`.
  - Hit in `T2` → move to most-recent end of `T2`.
  - Miss, found in `B1` → increase `p` (more room for recency) → evict if needed → load from DB and insert into `T2`.
  - Miss, found in `B2` → decrease `p` (more room for frequency) → evict if needed → load from DB and insert into `T2`.
  - Total miss → trim oldest ghost if `T1 + B1` or `T2 + B2` overflows → evict if at capacity `c` → load from DB and insert into `T1`.
- **Pros and cons:** Resists one-time scans and adapts to shifting hot sets better than plain LRU or LFU. Higher complexity and extra metadata memory.
- **Best for:** Storage engines, block caches, mixed OLTP read workloads.
- **Watch-outs:** Extra bookkeeping and tuning overhead compared to sampled LRU.

### Eviction Policy Comparison

| Policy | Signal used | Scan resistance | Overhead | Main weakness |
| :--- | :--- | :--- | :--- | :--- |
| LRU | Last access time | Low | Low to moderate | Large scans evict hot keys |
| LFU | Access count | High | Moderate | Stale favorites without decay |
| FIFO | Insertion order | Low | Very low | Ignores popularity |
| MRU | Most recent access | Situational | Low | Hurts normal recency traffic |
| Random | None | Moderate | Lowest | Unpredictable hot-key drops |
| TTL-based | Age / expiry | N/A (time-bound) | Low | Expiration spikes without jitter |
| ARC | Recency + frequency | High | Higher | Complex state and metadata |

<div align="center">
  <img src="diagrams/eviction_policies.svg" width="1200" />
</div>

<br>

---

## Cache Invalidation Strategies

Invalidation decides how old cache entries get removed or replaced when underlying data changes.

### TTL Expiration

Lets entries expire automatically after a set duration.

- **How it works:** Writes do not explicitly touch the cache; readers see a miss after the deadline and reload from the database.
- **Best for:** Data where brief staleness is acceptable (leaderboards, public configs, feeds).
- **Watch-outs:** Too-short TTLs overload the database; too-long TTLs serve outdated values.

### Explicit Delete on Write

Deletes the cache key right after (or before) updating the database.

- **How it works:** Update DB → delete cache key → next read reloads fresh data.
- **Best for:** Most Cache-Aside systems where rebuilding a value on read is cheaper than updating it on every write.
- **Watch-outs:** Failed deletes leaving stale keys; concurrent reads re-populating old data during a slow write.

### Double Delete (Delayed Delete)

Deletes the cache key before and after a database write, sometimes with a short delay.

- **How it works:** Delete key → update DB → wait briefly (optional) → delete key again.
- **Best for:** Reducing race conditions where an in-flight reader caches pre-update data right after the DB write starts.
- **Watch-outs:** Adds latency and still cannot guarantee zero races under heavy concurrency.

### Event-Driven / CDC Invalidation

Streams database changes (via outbox tables, Kafka, or CDC) to workers that evict or refresh cache keys.

- **How it works:** DB commit → change event → consumer invalidates affected cache keys or derived views.
- **Best for:** Multi-service architectures, denormalized read models, shared caches.
- **Watch-outs:** Consumer lag, out-of-order events, duplicate deliveries needing idempotency.

### Versioned / Key-Based Invalidation

Embeds a version number, content hash, or updated timestamp in the cache key.

- **How it works:** Bump version on update → new reads use `item:v2` while `item:v1` fades out naturally.
- **Best for:** Immutable artifacts, API responses, multi-layer CDN + browser caches.
- **Watch-outs:** Old versions lingering until eviction if memory is tight.

### Tag / Surrogate-Key Invalidation

Groups related cache entries under shared tags so one change can clear a whole set.

- **How it works:** Tag entries (for example, `product:42`, `category:shoes`) → purge by tag when a dependency changes.
- **Best for:** Page fragments, catalog listings, edge and reverse proxy caches.
- **Watch-outs:** Broad tags causing large purges and origin spikes.

<div align="center">
  <img src="diagrams/cache_invalidation_strategies.svg" width="1200" />
</div>

<br>

---

## Cache Consistency with the Database

Caches rarely share atomic transactions with databases, so consistency is a spectrum of trade-offs. Closer to strong consistency → higher coordination cost, lower throughput, and stricter failure handling.

### Consistency Models in Practice

- **Strong / read-your-own-writes:** Readers always see their own latest update (and sometimes global latest state).
  - **How it works:** Bypass the cache for recent writes, route reads to the primary DB after a mutation window, use versioned keys/tokens, or update via coordinated write-through with atomic/conditional checks.
  - **Best for:** Account balances, checkout/inventory state, profile edits right after saving.
  - **Watch-outs:** Higher latency, extra routing state (session/user sticky windows), cache bypasses during bursts.
- **Bounded staleness:** Data can lag, but only up to a known time window, version gap, or replica offset.
  - **How it works:** Pair TTLs with SLA checks, attach monotonic `updated_at`/version metadata, or gate cache fills on replication lag metrics.
  - **Best for:** Pricing feeds, catalog metadata, SLA-backed dashboards.
  - **Watch-outs:** Hard to guarantee exact bounds during network partitions, clock skew, or queue backlogs.
- **Eventual consistency:** Replicas and caches converge once writes stop, with no strict upper bound on how long a key stays stale.
  - **How it works:** Rely on TTL expiry, async invalidation events, or CDC consumers without blocking writes on cache convergence.
  - **Best for:** Social feeds, view counts, recommendations, non-critical lookups.
  - **Watch-outs:** Confusing UX if users see old state disappear and reappear across refreshes.

### Common Consistency Hazards

- **Write-delete race:** Reader misses cache → reads old DB row → writer updates DB and deletes cache → reader writes old DB row back into cache.
  - **Impact:** Stale value stays stuck in cache until TTL expiry or another write.
- **Dual-write split brain:** Cache write succeeds and DB write fails (or vice versa), or two writers interleave out of order.
  - **Impact:** Permanent drift between cache and source of truth without outbox/CDC or reconciliation.
- **Cache stampede on miss:** Many requests miss the same hot key at once (cold start, expiry, or mass purge) → all hit the DB together.
  - **Impact:** Connection pool exhaustion, tail-latency spikes, cascading timeouts.
- **Replication lag reads:** Writer updates primary → invalidation runs → reader populates cache from a lagging read replica.
  - **Impact:** Re-introduces stale rows right after a delete.

### Practical Mitigations

- **Singleflight / request coalescing:** Collapse concurrent misses for the same key into one in-flight DB query, then fan out the result.
  - **Watch-outs:** One slow or failed DB call can stall all waiters unless bounded by timeouts and circuit breakers.
- **Compare-and-swap / fencing tokens:** Attach a monotonic version, sequence number, or timestamp to cache writes so older payloads cannot overwrite newer ones.
  - **Watch-outs:** Requires clock discipline or DB/CDC-generated sequence numbers across writers.
- **Jittered TTLs + stale-while-revalidate:** Add random spread to expirations to prevent synchronized waves, and serve slightly stale data while refreshing asynchronously.
  - **Watch-outs:** Needs explicit fallback rules when background refreshes fail repeatedly.
- **Periodic reconciliation:** Run background audits, CDC replay, or sampled DB-vs-cache diffs to heal missed deletes and drift.
  - **Watch-outs:** Throttle scans so backfill jobs do not starve live read/write traffic.

<div align="center">
  <img src="diagrams/cache_db_consistency.svg" width="1200" />
</div>

<br>

---

## Cache Warming

Cache warming preloads keys into the cache before traffic arrives so cold starts do not hit the database. Pre-populating hot keys → smoother p99 latency during cutovers, fewer connection pool spikes, and faster recovery after evictions.

- **How it works:** A batch job, deploy hook, or replay script reads top keys or recent traffic logs → fetches fresh values from the DB or origin → writes them into the cache with jittered TTLs ahead of cutover.
- **When to use:** New deployments, regional failovers, flash sales, cache cluster replacements, large cold-start migrations.
- **When to avoid:** Huge keyspaces with low reuse (wastes memory and DB IOPS), rapidly changing data that would immediately go stale.
- **Watch-outs:** Throttling warmers (rate limits, concurrency caps, read-replica routing) so they do not starve live DB traffic; warming all tiers or shards evenly (avoiding single-pod in-process blind spots); handling partial failures and retries cleanly.

### Warming Approaches

- **Top-N / historical replay:** Seed the most-read keys from access logs, metrics, or analytics.
  - **How it works:** Export top keys by hit count → batch-fetch in bounded chunks → write to cache with TTL jitter.
  - **Best for:** Predictable catalogs, homepages, high-traffic tenant configs.
  - **Watch-outs:** Stale logs missing brand-new launches; duplicate keys causing redundant DB queries.
- **Shadow / dual-read ramp (migration warmup):** Mirror or sample live traffic to warm a new or cold cache before flipping reads over.
  - **How it works:** Send 1% to 10% of live reads (or mirrored traffic) to populate the target cache while serving responses from the primary path → ramp up once hit ratio stabilizes.
  - **Best for:** Zero-downtime cache migrations, new serialization formats, multi-region cutovers.
  - **Watch-outs:** Side effects on non-idempotent handlers; extra compute, network, or DB load during the ramp.
- **Incremental / lazy-assisted (startup + on-demand):** Seed only a small critical set on boot, then let the rest populate lazily on misses.
  - **How it works:** Preload core reference data or top-N keys on startup → rely on Cache-Aside or Read-Through (with singleflight) for the long tail.
  - **Best for:** Autoscaling pods, fast container restarts, wide keyspaces with skewed demand.
  - **Watch-outs:** Brief latency bumps on un-warmed medium-frequency keys.
- **Key difference:** Shadow / dual-read ramp uses **live traffic** for **cutovers/migrations**, while incremental / lazy-assisted uses a **small boot seed + lazy misses** for **fast startup and bounded memory**.

<div align="center">
  <img src="diagrams/cache_warming.svg" width="1200" />
</div>
