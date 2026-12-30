# Sharding strategies

## Vertical vs horizontal partitioning

Partitioning breaks a large table into smaller slices so queries stay fast and storage stays manageable.

### Vertical partitioning

* Splits a table by columns based on access patterns or payload size.
  * Hot columns (`id`, `email`, `plan`) stay in one table so frequent lookups fit in RAM.
  * Cold or large columns (`bio`, `avatar_blob`) move to a separate table.

* **Pros:** Keeps hot working sets cached, isolates heavy payloads, and usually requires no routing layer.
* **Cons:** Still hits a single-node ceiling as row counts climb, and full-record reads can require joins or extra round trips.
* Best when wide columns or large blobs bloat the working set on one machine.

### Horizontal partitioning

* Splits a table by rows using a partition key while keeping the exact same schema on every slice.
  * Each slice owns a disjoint subset of records (such as `user_id` ranges or hashed keys).

* **Pros:** Scales storage and write throughput past one machine and bounds failure domains to a subset of rows.
* **Cons:** Adds routing logic, complicates cross-slice queries, and requires rebalancing when traffic or data skews.
* Best when row counts, write throughput, or disk I/O outgrow one server.

### Partitions vs. shards

* **Partition**: Any slice of data, even when all slices remain on a single database node.
  * Improves page cache hit rates, partition pruning, and index sizes locally.

* **Shard**: A horizontal partition placed on its own independent node.
  * Scales storage and write capacity across machines and isolates failure domains.

<div align="center">
  <img src="diagrams/vertical_horizontal_partitioning.svg" width="1200" />
</div>

<br>

---

## Database federation

Database federation splits one large database into separate databases by function or domain, such as `users_db`, `orders_db`, and `products_db`. It is the multi-database form of vertical partitioning, where each database owns its own schema, storage engine, and compute resources.

* **How it works**
  * Requests route directly to the database that owns a specific business capability instead of hitting one shared instance.
  * A checkout flow reads item details from `products_db`, checks the account in `users_db`, and writes the purchase to `orders_db`.

* **Key benefits**
  * **Smaller working sets:** Each database caches only its own active tables and indexes, keeping hot data in RAM.
  * **Independent scaling:** You can size hardware, storage, and read replicas to match each domain's traffic profile.
  * **Operational isolation:** Slow queries, lock contention, maintenance spikes, and failovers stay contained inside one domain instead of impacting the entire system.

* **Key limitations**
  * **Cross-database joins move to the app:** The database engine can no longer run SQL joins or enforce foreign keys across domains.
  * **Multi-database transactions lose single-DB ACID:** Atomic writes spanning multiple databases must move into application-level coordination (such as sagas, outbox patterns, or idempotent consumers).
  * **Single-domain ceiling still applies:** Federation does not solve a single hot table (like a massive `orders` table) outgrowing one machine; horizontal sharding is still required there.

* **Cross-domain data flow**
  * Replace ad-hoc cross-DB queries with API composition, denormalized reference copies, or CDC streams → warehouse for reporting.

* **Watch-outs**
  * Keep schemas and write ownership strictly separated so teams do not rebuild a distributed monolith through shared tables or circular dependencies.

<div align="center">
  <img src="diagrams/database_federation.svg" width="1200" />
</div>

<br>

---

## Range-based sharding

Range-based sharding assigns each shard a contiguous span of keys (for example, `A–F`, `G–M`, `N–Z`, or `2026-01` to `2026-03`). Instead of scrambling rows across the cluster, records with neighboring keys stay close together.

* **How it works**
  * A routing table or partition map stores the min and max key bounds for each shard.
  * Point lookups and range scans hit only the shards whose boundaries overlap the query, keeping nearby records together on disk or in sorted indexes.

* **Splits and merges**
  * When a range crosses a size, write, or IOPS threshold, the system splits it into two smaller ranges and moves one half to a less loaded node.
  * When ranges shrink after deletes or expiration, adjacent ranges can merge to reduce metadata overhead and idle shards.

* **Monotonic key trap**
  * Keys that always move in one direction (auto-increment IDs, timestamps, append-only sequence numbers) send every new insert to the tail shard.
  * Reads can also skew if recent data gets all the traffic while older ranges sit cold.

* **Pros:** Fast range scans, natural data locality for ordered reads, and straightforward retention or archival by dropping old ranges.
* **Cons:** Vulnerable to write hotspots on monotonic keys, uneven shard sizes when distributions shift, and split/merge coordination overhead during traffic spikes.
* **Watch-outs:** Hot-key mitigations (such as salting, composite keys, or choosing a different shard key) live in `shard_keys_and_hotspots.md` rather than here.

<div align="center">
  <img src="diagrams/range_based_sharding.svg" width="1200" />
</div>

<br>

---

## Hash-based sharding

Hash-based sharding picks a shard using `hash(key) % N`. Instead of keeping neighboring keys together on disk, it scrambles IDs so writes spread evenly across the cluster.

* **How it works**
  * The router or client hashes the shard key (for example, `user_id`) and takes modulo `N`.
  * Single-key lookups and writes go straight to one shard, giving uniform spread when keys are well-distributed.

* **Key skew**
  * Uniform hashing removes monotonic tail hotspots (auto-increment IDs, timestamps), so new rows do not pile onto one node.
  * It does not fix heavy-hitter keys because a giant tenant or viral ID still produces the same hash every time, sending all of that traffic to one shard.

* **Range scans**
  * Hashing destroys key order, so adjacent keys rarely live on the same machine.
  * Queries like `BETWEEN`, prefix scans, or global `ORDER BY` turn into scatter-gather fan-outs across shards plus a merge-sort.

* **Why `N` changes hurt**
  * Adding or removing a shard changes `N`, shifting the remainder for most existing keys.
  * That causes heavy data movement, cache misses, and harder TTL or bulk archival drops.

* **Pros:** Sequential keys spread evenly across shards for writes, and single-key point lookups go directly to one shard without scanning others.
* **Cons:** No range locality, forcing scatter-gather queries across shards, harder TTL or bulk archival drops, and heavy key remapping whenever `N` changes.
* **Watch-outs:** Consistent hashing fixes modulo remapping.

<div align="center">
  <img src="diagrams/hash_based_sharding.svg" width="1200" />
</div>

<br>

---

## Consistent hashing, virtual nodes

Consistent hashing maps both shards and hashed keys onto a shared ring so adding or removing a node only moves a small slice of keys instead of reshuffling the whole dataset.

* **How it works**
  * A key hashes to a position on the ring and routes clockwise to the next owning shard.
  * When a node joins, it takes over only the keys sitting in its immediate predecessor's arc; when a node leaves, its keys shift to the next shard clockwise.


* **Virtual nodes and replicas**
  * Virtual nodes (vnodes) assign multiple positions on the ring to each physical shard, cutting variance across nodes and letting you weight shards by RAM, CPU, or disk capacity.
  * Replica placement walks clockwise to the next `R - 1` distinct physical shards so a single machine loss does not drop all copies.


* **Pros:** Bounded rebalancing on node changes, smoother migration pacing, capacity-weighted assignment, and straightforward replica placement.
* **Cons:** Extra ring and metadata complexity, potential hot vnodes under extreme key skew, and slightly trickier range-scan ordering.
* **Watch-outs:** Keep vnode counts balanced so variance stays low without bloating gossip traffic or routing tables.

<div align="center">
  <img src="diagrams/consistent_hashing_vnodes.svg" width="1200" />
</div>

<br>

---

## Directory / lookup-based sharding

Directory / lookup-based sharding stores an explicit key-to-shard or range-to-shard mapping table, decoupling shard placement from arithmetic formulas.

* **How it works**
  * Clients or proxies read the mapping (usually from a local cache) to route each request to the target shard.
  * Moving a hot tenant or splitting uneven ranges happens by copying rows first, then atomically updating the mapping.

* **Consistency and caching**
  * Caches cut the extra lookup hop, but stale entries can misroute writes during moves.
  * Fence stale mappings with epoch or version checks, and replicate the lookup store so routing does not stall on one node.

* **Pros:** High placement flexibility, easy VIP tenant pinning, and clean migrations for uneven shard sizes.
* **Cons:** Extra lookup hop or cache-invalidation risk, plus a critical metadata dependency that can become a single point of failure if under-replicated.
* **Watch-outs:** Keep client/proxy routing mechanics in `querying_and_routing.md`, and verify version fences before retiring old shards.

<div align="center">
  <img src="diagrams/directory_based_sharding.svg" width="1200" />
</div>

<br>

---

## Geo-based sharding

Geo-based sharding pins rows to shards in specific regions (for example, EU user data on EU shards) to lower local latency and meet data-residency rules.

* **How it works**
  * A region or residency tag determines the home shard set, keeping local reads and writes close to users.
  * Cross-region queries fan out to remote shards, and traveling or relocating users require explicit home-shard updates.

* **Pros:** Lower latency for regional traffic and cleaner compliance with residency or sovereignty rules.
* **Cons:** Cross-region queries add latency and coordination overhead, user moves trigger migrations, and uneven regional traffic can leave shards imbalanced.
* **Watch-outs:** Separate residency pinning from cross-region replication policies so failover does not accidentally violate data boundaries.

<div align="center">
  <img src="diagrams/geo_based_sharding.svg" width="1200" />
</div>

<br>

---

## Composite and locality-aware sharding

Composite and locality-aware sharding combines routing rules when a single pure strategy leaves gaps in ordering, balance, or locality.

* **Patterns**
  * Composite keys such as `(tenant_id, created_at)` route rows by tenant while keeping each tenant's history ordered locally inside a shard.
  * Locality-aware hybrids pair coarse region or tenant placement with local hashing or range partitions inside each shard.

* **Watch-outs:** Oversized tenants still cause skew on composite keys, and strict locality rules can limit global rebalancing.

<div align="center">
  <img src="diagrams/composite_locality_sharding.svg" width="1200" />
</div>

<br>

---

## Choosing a strategy

* **Range-based:** Best fit for ordered scans and range pruning, provided monotonic tail writes stay under control.
* **Hash-based (`% N`):** Clear mental model for uniform spread on a fixed shard count, but a poor fit when cluster size changes often.
* **Consistent hashing / vnodes:** Strong default for elastic clusters where nodes join, leave, or rebalance regularly.
* **Directory / lookup-based:** Best choice for custom tenancy rules, VIP isolation, or explicit, targeted migrations.
* **Geo-based / composite:** Best fit when residency, regional latency, or per-tenant ordering matters more than uniform global placement.

<div align="center">
  <img src="diagrams/sharding_strategies.svg" width="1200" />
</div>
