# Shard keys and hotspots

## Choosing a shard key, high vs low cardinality

Your shard key picks which shard holds each row, so getting it wrong early is expensive to fix later. A poor choice creates hot shards, forces scatter-gather reads, and makes future moves harder.

* **What makes a good shard key**
  * High cardinality gives you way more distinct values than shards, so you still have room to split as data grows.
  * Even spread across both disk size and request rate stops one shard from maxing out CPU or IOPS while others sit mostly idle.
  * Query alignment matches your everyday filters and joins, letting most requests stay on one shard instead of fanning out.
  * Immutability keeps the key unchanged after insert, avoiding cross-shard deletes and re-inserts on updates.

* **Low-cardinality trap**
  * Fields with only a few values (like `status`, `gender`, `plan_tier`, or `country`) put a hard ceiling on how many shards actually help.
  * Even across dozens of countries, real traffic rarely balances out because a few regions drive most reads and writes.

* **Monotonic keys**
  * Values that only go up (auto-increment IDs, timestamps, append-only sequences) push every new write to the tail shard in range sharding.
  * Hashing evens out those writes across shards, though you give up range-scan locality for time-ordered reads.

* **Composite keys**
  * Pairing a coarse routing column with a finer one (such as `(customer_id, order_id)` or `(user_id, created_at)`) keeps related rows colocated while giving you finer boundaries to split oversized groups.
  * Queries that filter on the leading column still target a single shard, while the trailing column preserves local ordering inside that shard.

* **Effects on queries, joins, and resharding**
  * Queries missing the shard key trigger scatter-gather fan-outs, pushing up tail latency and coordinator work.
  * Joins across tables sharing the same shard key run locally on one shard, whereas mismatched keys force merges in the app.
  * High-cardinality, immutable keys let you split ranges or move chunks later without rewriting row IDs.

* **Watch-outs:** Uniqueness alone is not enough; make sure your busiest reads and writes actually filter on the key.

<div align="center">
  <img src="diagrams/shard_key_cardinality.svg" width="1200" />
</div>

<br>

---

## Hotspots, celebrity problem, key salting

Even with a clean schema, load skews whenever a small slice of keys absorbs a disproportionate share of reads, writes, or storage.

* **Why load skews**
  * Skewed access patterns send most traffic to a few popular records (a viral post, a flash-sale item, or a breaking-news thread).
  * Monotonic keys pile new writes onto one range boundary at the tail of the keyspace.
  * The celebrity problem happens when one massive account or enterprise customer generates far more writes or fan-out than an average user.

* **How to detect hotspots**
  * Track per-shard QPS, read and write latency, CPU, IOPS, lock contention, and storage growth instead of relying on cluster-wide averages.
  * A calm cluster average can hide one shard sitting at 95% CPU while the rest run at 20%.

* **What salting is**
  * Key salting appends a short random or hashed suffix (such as `0` through `K - 1`) to a hot key so its writes spread across multiple shards instead of hammering one partition.
  * For example, `post_42` becomes `post_42#0` through `post_42#9` under a salt factor of 10.

* **Mitigations**
  * **Key salting (suffixing)** spreads write spikes for one hot key across `K` salted buckets as described above.
  * **Splitting hot-key data** breaks an oversized customer or bucket into sub-ranges or compound keys so its rows no longer live on one physical machine.
  * **Caching** serves hot reads from an in-memory cache or CDN to keep repetitive traffic off the owning shard.
  * **Dedicated shards** isolates giant accounts or noisy neighbors onto their own shards so they cannot degrade latency for smaller users.
  * **Sharded counters** replaces a single hot row (`likes_count`) with `K` sub-counters across shards, then sums them asynchronously or on read.

* **Read-side cost of salting**
  * Salting fixes write hotspots by turning one logical key into `K` physical keys, forcing reads to fan out across all `K` buckets and merge the results.
  * Keep the salt factor `K` small and scoped to known hot keys rather than salting every key in the table.

* **Watch-outs:** Apply salting selectively to hot keys only, because uniform salting forces scatter-gather reads even for cold records.

<div align="center">
  <img src="diagrams/hotspots_salting.svg" width="1200" />
</div>

<br>

---

## Rebalancing / resharding strategies

Resharding changes the number of shards or shifts key boundaries while the database keeps serving live traffic.

* **When to reshard**
  * Disk space runs low or compaction headroom shrinks on one or more shards.
  * Sustained CPU, memory, or IOPS pressure hurts tail latency even after query tuning and caching.
  * Ongoing hotspots overload one shard while the rest of the cluster still has spare capacity.

* **Fixed partitions vs dynamic splitting**
  * **Fixed partitions** set up many more logical slots upfront than physical nodes (for example, 1,024 slots across 8 shards), then rebalance by moving whole slots without changing hash math.
  * **Dynamic splitting** starts small and automatically splits any range or partition that crosses a size or load limit, merging small neighbors when data shrinks.

* **Why `hash(key) % N` hurts**
  * Changing `N` shifts the remainder for almost every key, triggering mass data movement and cache misses.
  * Ring-based hashing and slot maps avoid that by moving only the slices tied to added or removed nodes.

* **Online migration steps**
  1. **Snapshot copy** streams a consistent snapshot of the target range to the new shard while the old one stays live.
  2. **Catch-up via dual-write or change stream** mirrors ongoing writes (through dual-writes or a CDC / WAL stream) until the new shard catches up.
  3. **Verify parity** checks row counts, checksums, or sample reads across both shards so nothing was dropped or reordered.
  4. **Cut over** flips the routing pointer atomically to the new shard, drains in-flight traffic, and drops the old copy only after a safety window.

* **Automatic vs operator-triggered rebalancing**
  * Automatic rebalancing reacts quickly to steady growth and node loss, though loose thresholds can cause thrashing during short spikes.
  * Operator-triggered rebalancing gives clearer maintenance windows and tighter control over network, disk, and replica load.

* **Watch-outs** Throttle background snapshot and catch-up streams tightly so rebalancing does not starve live traffic of disk I/O or bandwidth.

<div align="center">
  <img src="diagrams/resharding_strategies.svg" width="1200" />
</div>