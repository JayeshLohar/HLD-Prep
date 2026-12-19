# Cache Failure Modes

<!--
Covers:
- Cache stampede / thundering herd / dog-piling; fixes: locking, request coalescing, probabilistic early expiry
- Cache penetration (keys that don't exist): Bloom filter, caching nulls
- Cache avalanche (many keys expiring at once): jittered TTLs
- Hot keys: replication, local caching, key splitting
-->

## Cache Stampede / Thundering Herd / Dog-Piling

A popular cache entry expires (or is cold) at the exact moment many concurrent requests ask for it, so all of them miss and hit the database together.

- **How it happens:** Hot key expires → N concurrent readers miss → N identical DB queries fire → DB CPU/connections spike → p99 latency balloons or timeouts cascade.
- **Fixes:**
  - **Distributed locking / mutex:** Only one worker acquires the lock for a key and reloads from DB; others wait briefly or retry. Watch-outs: lock timeouts, deadlocks, and stale/stuck lock holders.
  - **Request coalescing (singleflight):** Collapse in-flight misses for the same key into one DB call and fan out the result to waiters. Watch-outs: bounded timeouts so one slow DB query does not stall all callers.
  - **Probabilistic early expiry (XFetch / PER):** Before TTL runs out, a reader randomly refreshes the key early based on remaining TTL and reload cost. Watch-outs: requires a fallback/stale value if the early refresh fails.

<br>

---

## Cache Penetration

Requests repeatedly ask for keys that do not exist anywhere (neither in cache nor in the database), so every lookup misses and hits the database.

- **How it happens:** Invalid IDs, scrapers, or enumeration attacks → cache miss → DB returns empty → nothing gets cached → repeat forever.
- **Fixes:**
  - **Bloom filter (or cuckoo/XOR filter):** Check a compact probabilistic set before querying the DB; if it says "definitely absent," reject immediately. Watch-outs: false positives still hit DB, false negatives cannot happen if maintained properly, rebuild/sync cost on inserts.
  - **Caching nulls / negative caching:** Store a sentinel (`NULL` or `NOT_FOUND`) with a short TTL so repeated misses stay in cache. Watch-outs: memory bloat on huge attack keyspaces, stale negatives right after a new record is created (invalidate on insert).

<br>

---

## Cache Avalanche

A large batch of cache keys expires around the same time (or the cache cluster itself degrades), triggering a massive wave of DB misses.

- **How it happens:** Bulk load sets identical TTLs → keys expire together → sudden DB overload → slow DB causes retries → wider outage.
- **Fixes:**
  - **Jittered TTLs:** Add random variance to expiration times (for example, `base_ttl + random(0, jitter)`) so keys drain gradually instead of all at once.
  - **Layered defenses:** Pair with circuit breakers, load shedding, stale-while-revalidate fallbacks, and warmed/replicated clusters so a single node flap does not empty the whole tier.

<br>

---

## Hot Keys

A tiny subset of keys receives a disproportionate share of reads or writes, saturating one shard, NIC, or replica while the rest of the cluster sits idle.

- **How it happens:** Viral item, flash sale, or global config key → consistent hashing pins it to one shard → single-shard CPU/bandwidth maxes out.
- **Fixes:**
  - **Replication / read replicas:** Fan out hot reads across multiple replicas or secondary cache copies so no single shard carries all traffic.
  - **Local (in-process) caching:** Keep ultra-hot keys in pod memory with short TTLs to absorb repeated reads before they reach the network tier. Watch-outs: drift across pods and GC pressure.
  - **Key splitting (salting):** Spread a hot key across N suffixed slots (`key:0` .. `key:N-1`) and read/write a random shard. Watch-outs: harder invalidation (must clear all N slots) and extra read fan-out if aggregating.

<br>

---

<div align="center">
  <img src="diagrams/cache_failure_modes.svg" width="1200" />
</div>
