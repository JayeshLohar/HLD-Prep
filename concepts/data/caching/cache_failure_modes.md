# Cache Failure Modes

<!--
Covers:
- Cache stampede / thundering herd / dog-piling; fixes: locking, request coalescing, probabilistic early expiry
- Cache penetration (keys that don't exist): Bloom filter, caching nulls
- Cache avalanche (many keys expiring at once): jittered TTLs
- Hot keys: replication, local caching, key splitting
-->

Failure modes happen when cache misses, skewed traffic, or cluster hiccups turn a fast read layer into a database multiplier.

## Cache Stampede / Thundering Herd / Dog-Piling

A popular cache entry expires (or is cold) at the exact moment many concurrent requests ask for it, so all of them miss and hit the database together.

- **How it happens:** Hot key expires → N concurrent readers miss → N identical DB queries fire → DB CPU/connections spike → p99 latency balloons or timeouts cascade.
- **Fixes:**
  - **Distributed locking / mutex:** Only one worker acquires the lock for a key and reloads from DB; others wait briefly, serve stale, or retry.
    - **How it works:** Reader misses → tries `SET lock:<key> <owner_id> NX PX <ttl>` → winner fetches DB, populates cache, and releases via a Lua check-and-delete script → losers wait with short backoff, fall back to a stale copy, or fail fast.
    - **Pros:** Strongest single-cluster guard against duplicate DB reloads; short TTLs let crashed leaders self-heal.
    - **Cons:** Extra lock round trip on misses; slow leaders make waiters burn threads or hit p99 timeouts.
    - **Watch-outs:** Lock timeouts, deadlocks (enforce key ordering if locking multiple keys), stale/stuck lock holders, and GC/pause races (use fencing tokens if writes also touch downstream state).
  - **Request coalescing (singleflight):** Collapse duplicate in-flight misses for the same key into one DB call and fan out the result to waiters.
    - **How it works:** Reader misses → looks up an in-process `key → in-flight promise/future` map → first caller launches the DB load → concurrent callers on the same pod await that promise → result or error fans out when done.
    - **Pros:** Zero Redis lock overhead; cleanly absorbs bursts per app pod with no dangling locks on crashes.
    - **Cons:** Scoped to one process (`N` pods can still fire up to `N` DB calls); if the leader query fails or times out, all attached callers share that failure.
    - **Watch-outs:** Bounded timeouts so one slow DB query does not stall all callers, guaranteed cleanup on panics/cancellations, and tenant isolation so one slow key does not starve shared pools.
  - **Probabilistic early expiry (XFetch / PER):** Before TTL runs out, a reader randomly refreshes the key early based on remaining TTL and reload cost.
    - **How it works:** Store value plus metadata (`delta` = previous reload time, `ttl`, `expiry`) → on read, compute a refresh chance that rises as `now` nears `expiry` and as `delta` grows (e.g., `now - delta * beta * ln(rand) >= expiry`) → if triggered, refresh early and reset TTL before hard expiration.
    - **Pros:** Smooths out stampedes *before* the key expires; keeps p99 steadier on ultra-hot keys without distributed locks.
    - **Cons:** Extra metadata bookkeeping, `beta` tuning, and wasted DB refreshes on keys that are about to go cold.
    - **Watch-outs:** Always keep a fallback/stale value if the early refresh fails, cap concurrent background refreshes during DB slowdowns, and watch for clock skew across nodes.

<div align="center">
  <img src="diagrams/cache_stampede.svg" width="1200" />
</div>

<br>

---

## Cache Penetration

Requests repeatedly ask for keys that do not exist anywhere (neither in cache nor in the database), so every lookup misses and hits the database.

- **How it happens:** Invalid IDs, scrapers, or enumeration attacks → cache miss → DB returns empty → nothing gets cached → repeat forever.
- **Fixes:**
  - **Bloom filter (or cuckoo/XOR filter):** Check a compact probabilistic set before querying the DB; if it says "definitely absent," reject immediately.
    - **How it works:** On startup/warmup, load existing IDs into the filter → on read, check the filter first → if absent, return 404/empty immediately → if possibly present, proceed to cache/DB → on new record creation, add the key to the filter.
    - **Pros:** Tiny RAM footprint for huge keyspaces; stops bot/enumeration traffic before it touches cache or DB.
    - **Cons:** False positives still leak through to the DB; standard Bloom filters cannot delete items cleanly without rebuilding or using counting/cuckoo/XOR variants.
    - **Watch-outs:** False positives still hit the DB, false negatives cannot happen if maintained properly, and rebuild/sync lag on inserts or multi-pod updates can cause temporary misses.
  - **Caching nulls / negative caching:** Store a sentinel (`NULL` or `NOT_FOUND`) with a short TTL so repeated misses stay in cache.
    - **How it works:** Cache misses DB → write a distinct sentinel value with a short, jittered TTL (e.g., 30–120s) → subsequent lookups hit the cache and short-circuit → on record creation, delete or overwrite the sentinel.
    - **Pros:** Simple to drop into existing cache-aside code; handles deletes/updates naturally with TTLs.
    - **Cons:** High-cardinality scans can still churn memory; less effective than a filter against completely random, ever-changing attack IDs.
    - **Watch-outs:** Memory bloat on huge attack keyspaces (keep TTL short and scope to `volatile-*` eviction), and stale negatives right after a new record is created (invalidate on insert or use write-through).
  - **Input validation & rate limits (practical extra):** Reject malformed IDs/formats at the API gateway and throttle abusive per-IP/per-token miss rates before they ever reach the read path.

<div align="center">
  <img src="diagrams/cache_penetration.svg" width="1200" />
</div>

<br>

---

## Cache Avalanche

A large batch of cache keys expires around the same time-or the cache cluster itself degrades-triggering a massive wave of DB misses.

- **How it happens:** Bulk load sets identical TTLs → keys expire together → sudden DB overload → slow DB causes retries → wider outage.
- **Fixes:**
  - **Jittered TTLs:** Add random variance to expiration times (for example, `base_ttl + random(0, jitter)`) so keys drain gradually instead of all at once.
    - **How it works:** On cache write, pick `ttl = base_ttl + uniform_or_gaussian_jitter()` → different keys expire across a window rather than one timestamp → reloads spread smoothly over time.
    - **Pros:** Zero extra infrastructure; eliminates synchronized expiration cliffs from batch jobs or deploys.
    - **Cons:** Slightly looser freshness guarantees (some entries live longer than `base_ttl`); can still lose if an entire cluster restarts.
    - **Watch-outs:** Keep jitter large enough relative to reload time (not just a few milliseconds), and avoid huge upper bounds on security/auth or price-sensitive keys.
  - **Layered defenses:** Pair with circuit breakers, load shedding, stale-while-revalidate fallbacks, and warmed/replicated clusters so a single node flap does not empty the whole tier.
    - **How it works:** Monitor DB error/latency budgets → trip circuit breakers or shed low-priority traffic when saturated → serve bounded stale/fallback responses where allowed → rebuild cache in staggered batches.
    - **Pros:** Protects the primary database during full-tier outages, not just TTL expiry waves.
    - **Cons:** Adds operational complexity, tuning thresholds, and explicit product trade-offs around degraded responses.
    - **Watch-outs:** Unbounded retries multiply an avalanche into a self-inflicted DDoS (always use exponential backoff + jitter + retry budgets), and ensure stale fallbacks have clear UI/API signaling when needed.
  - **Staggered warming & failover hygiene (practical extra):** Pre-warm critical keys in paced batches before traffic shifts, and use multi-AZ replicas/persistence where cold starts would otherwise overwhelm read replicas.

<div align="center">
  <img src="diagrams/cache_avalanche.svg" width="1200" />
</div>

<br>

---

## Hot Keys

A tiny subset of keys receives a disproportionate share of reads or writes, saturating one shard, NIC, or replica while the rest of the cluster sits idle.

- **How it happens:** Viral item, flash sale, or global config key → consistent hashing pins it to one shard → single-shard CPU/bandwidth maxes out.
- **Fixes:**
  - **Replication / read replicas:** Fan out hot reads across multiple replicas or secondary cache copies so no single shard carries all traffic.
    - **How it works:** Route reads to replicas (or mirror hot keys under secondary names) → keep writes on the primary → spread read QPS across N copies.
    - **Pros:** Straightforward read scaling without changing application key shapes much.
    - **Cons:** Does not fix hot writes (every write still hits the primary); replication lag can surface stale reads.
    - **Watch-outs:** Watch replica NIC/CPU saturation if one replica gets pinned by sticky clients, and verify failover promotion does not drop recent hot-key updates.
  - **Local (in-process) caching:** Keep ultra-hot keys in pod memory with short TTLs to absorb repeated reads before they reach the network tier.
    - **How it works:** Check a bounded L1 map (e.g., Caffeine/LRU) inside the app process → on miss or expiry, fetch from Redis/DB → set a short TTL (or pub/sub invalidation hint).
    - **Pros:** Sub-microsecond reads and dramatic drops in Redis network/CPU load during traffic spikes.
    - **Cons:** Per-pod memory duplication; invalidation across hundreds of pods is tricky.
    - **Watch-outs:** Drift across pods and GC pressure (cap size/entries strictly), and avoid L1 caching mutable balances or permission checks without tight bounds.
  - **Key splitting (salting):** Spread a hot key across N suffixed slots (`key:0` .. `key:N-1`) and read/write a random shard.
    - **How it works:** Pick `i = random(0, N-1)` → read/write `key:i` so slots hash across different nodes → for counters or aggregates, sum across all N slots when needed.
    - **Pros:** Breaks single-shard write and read bottlenecks for counters, feature flags, or read-heavy blobs.
    - **Cons:** Extra client logic and higher aggregate memory/write amplification.
    - **Watch-outs:** Harder invalidation (must clear or expire all N slots), extra read fan-out if aggregating, and uneven `N` can still leave skew if traffic is tiny.
  - **Request hedging & hot-key detection (practical extra):** Track top-K/LFU keys with telemetry (`HOTKEYS` / slow-shard metrics) and combine L1 caching with async refresh so one viral key does not drag down unrelated tenants on the same shard.

<div align="center">
  <img src="diagrams/hot_keys.svg" width="1200" />
</div>
