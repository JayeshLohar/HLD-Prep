# Index tuning

<!--
Covers:
- Index selectivity and cardinality
- When not to index
- Index maintenance cost, fragmentation
-->

Index tuning is the practice of **deciding which indexes deserve to exist, how they are shaped, and how they are maintained** based on real query traffic rather than guesswork.

## Index selectivity and cardinality

**Cardinality** describes how many distinct values a column (or key set) has, while **selectivity** measures how small a fraction of the table a given filter predicate returns.

- **Cardinality vs selectivity:**
  - **Cardinality (structural property):** High cardinality means many distinct values (for example, `email`, `order_id`, or `user_id`). Low cardinality means few distinct values (for example, `is_active` or `currency_code`).
  - **Selectivity (query-dependent property):** A filter is **highly selective** if it matches a tiny slice of rows (for example, `status = 'FAILED'` when only 0.2% of orders fail). Even a low-cardinality column can be selective for a rare value, and a high-cardinality column can have poor selectivity if a query uses `!=` or a wide `IN` list.
- **How the planner uses them:**
  - The optimizer uses table statistics and histograms to estimate how many rows will match a predicate.
  - A selective index seek reduces random I/O; a non-selective lookup can force thousands of extra page fetches, making a sequential/table scan cheaper.
- **Skew and correlation matter:**
  - **Data skew:** If 95% of rows share one `tenant_id` or `status`, a single index behaves very differently for hot vs cold keys.
  - **Column correlation:** When an index order closely matches physical row order (high correlation), range scans are much cheaper than when matching rows are scattered across the disk.
- **Watch-outs:**
  - Do not reject a low-cardinality column automatically without checking skew or combining it into a composite/partial index (for example, `(tenant_id, status, created_at)` or `WHERE status = 'PENDING'`).
  - Stale statistics can trick the planner into picking a bad index; refresh stats (`ANALYZE` in PostgreSQL, `ANALYZE TABLE` in MySQL) after major loads or deletes.

<div align="center">
  <img src="diagrams/selectivity_cardinality.svg" width="1200" />
</div>

<br>

---

## When not to index

Adding an index is easy; removing a harmful one under live traffic takes care. Sometimes the best index is **no index at all**.

- **Tiny or frequently scanned tables:** If a table fits in a few pages (such as small lookup/config tables), a sequential scan is often faster and avoids extra memory/write overhead.
- **Low-selectivity standalone filters:** Indexing a boolean or status column that returns 30% to 80% of rows usually wastes space unless paired with selective leading columns or a partial predicate.
- **Write-heavy append/ingest tables with few point reads:** High-throughput logs, telemetry, or event tables pay a heavy price for every secondary index on `INSERT` and compaction/flush cycles.
- **Un-sargable predicates without expression support:** Wrapping columns in functions or leading wildcards (for example, `WHERE YEAR(created_at) = 2026` or `LIKE '%abc'`) bypasses standard B-tree seeks unless rewritten as sargable ranges or backed by a matching functional/trigram index.
- **Duplicate or overlapping indexes:** If `(tenant_id, created_at, id)` already serves your queries on `(tenant_id)` and `(tenant_id, created_at)`, keeping separate single-column indexes adds redundant write work.
- **Watch-outs:**
  - Exception for constraints: Unique and primary key indexes still exist for **correctness**, even if read traffic on them is low.
  - Always check both read latency and write/storage headroom before creating a new index.

<div align="center">
  <img src="diagrams/when_not_to_index.svg" width="1200" />
</div>

<br>

---

## Index maintenance cost, fragmentation

Indexes are living data structures, not static snapshots. Over time, mutations introduce **bloat, page splits, and stale metadata** that quietly degrade both reads and writes.

- **Core maintenance costs:**
  - **Write amplification:** Every `INSERT`, `DELETE`, or key-affecting `UPDATE` updates the base table and every affected index, increasing WAL/redo volume and replica lag.
  - **Lock and latch contention:** Concurrent splits, merges, or vacuum/compaction passes can stall hot branches or delay checkpoints.
  - **Memory pressure:** Bloated indexes crowd out hot data pages in the buffer pool/OS cache, turning cached reads into disk I/O.
- **Fragmentation types:**
  - **Internal fragmentation (page slack):** Partially empty B-tree pages caused by splits, deletes, or conservative fill factors.
  - **External / logical fragmentation:** Out-of-order page links or scattered heap tuples (for example, from random UUIDv4 keys or heavy updates) that turn sequential scans into random seeks.
  - **LSM / segment overhead (columnar & LSM engines):** Compaction debt, tombstone accumulation, and unmerged files can slow scans until compaction catches up.
- **How to manage it safely:**
  - **How it works:** Track bloat and usage metrics -> prefer online/concurrent rebuilds (`REINDEX CONCURRENTLY`, online DDL) -> tune fill factor on high-update tables -> schedule maintenance during low-traffic windows.
  - **Pros:** Reclaims disk and RAM, restores scan locality, and stabilizes p99 latency.
  - **Cons:** Rebuilds consume CPU, disk I/O, temporary space, and can still cause replication lag if unthrottled.
  - **Watch-outs:** Do not schedule blind nightly index rebuilds on large production tables if fragmentation is low; rebuild targeted indexes with measurable bloat or poor scan ratios.

<div align="center">
  <img src="diagrams/index_maintenance_fragmentation.svg" width="1200" />
</div>

<br>

---

## Practical additions: Execution plans, skew, and index lifecycle

In interviews and production debugging, index tuning connects directly to planner diagnostics and change management.

- **Reading execution plans (`EXPLAIN`):**
  - Compare **estimated rows vs actual rows**; big mismatches usually signal stale stats, correlation issues, or skew.
  - Check **buffers/blocks read vs hit** and sort/spill nodes to verify whether an index actually saved I/O.
- **Handling hot-key skew:**
  - Isolate or partition extreme tenants/keys, use partial indexes for rare states, or pair B-tree indexes with caching/pre-aggregations when a single key dominates traffic.
- **Safe index lifecycle (add -> verify -> retire):**
  - **Add:** Create concurrently/online, monitor lock waits and replica lag, and verify plan adoption.
  - **Verify:** Watch p95/p99 latency, CPU, and buffer hit ratios after rollout.
  - **Retire:** Check index scan counters over a full business cycle (including month-end/batch jobs) before dropping unused indexes.

<div align="center">
  <img src="diagrams/plans_skew_index_lifecycle.svg" width="1200" />
</div>
