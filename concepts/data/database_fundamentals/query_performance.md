# Query performance

Most slow database incidents come down to a few recurring culprits: opening too many connections, reading way more rows than needed, firing chatty queries in loops, or scanning past huge offsets.

## Connection pooling

Databases are generally bad at handling thousands of raw OS threads and per-connection memory allocations; a pool reuses a bounded set of warm connections across workers.

- **How it works:** App pods borrow a connection from a pool → run the query → return it (or recycle it on error/max lifetime) → excess callers wait in a bounded queue or fail fast.
- **Sizing rule of thumb:** Keep pool sizes modest (often closer to CPU cores and disk spindles than raw pod counts) so you do not thrash context switches or buffer caches.
- **Transaction vs session pooling:** External poolers (like PgBouncer) can multiplex across transactions for better reuse, whereas session-scoped features (prepared statements, temp tables, advisory locks) need care.
- **Pros:** Protects DB memory/CPU during traffic spikes and cuts handshake overhead.
- **Cons:** Adds a hop and can hide connection leaks if timeouts are missing.
- **Watch-outs:** Set connection acquisition timeouts, leak detection, and separate read/write pools so reporting cannot starve checkout.

<div align="center">
  <img src="diagrams/connection_pooling.svg" width="1200" />
</div>

<br>

---

## Query optimisation, execution plans, EXPLAIN

`EXPLAIN` (and `EXPLAIN ANALYZE` on safe reads) shows how the planner intends to execute a query versus what actually happened at runtime.

- **How it works:** Parse and rewrite SQL → estimate row counts using statistics → pick join orders, access paths, and sort/hash operators → execute and compare estimated vs actual rows.
- **What to spot first:** Huge `rows` estimate mismatches (stale `ANALYZE`), unexpected sequential scans on big tables, disk spills in sorts/hashes, and high buffer reads.
- **SARGability & indexes:** Keep indexed columns unwrapped in predicates (avoid functions on the column), match composite index column order to equality + range + sort needs, and use covering/partial indexes where appropriate.
- **Pros:** Turns guesswork into measurable I/O and latency fixes.
- **Cons:** Plans can flip with parameter sniffing, skew, or stale stats.
- **Watch-outs:** Always check actual side effects before running `EXPLAIN ANALYZE` on mutations, and verify index gains against write amplification.

<div align="center">
  <img src="diagrams/query_optimisation_explain.svg" width="1200" />
</div>

<br>

---

## The N+1 query problem

Fetching a list of `N` parent records and then issuing one separate query per parent for its children multiplies network round trips and planner overhead.

- **How it works:** Run `SELECT ... FROM orders LIMIT 50` → loop over 50 rows → run `SELECT ... FROM line_items WHERE order_id = ?` 50 times (51 queries total).
- **Fixes:**
  - **Batch loading / `IN` or `ANY` joins:** Fetch all needed child rows in one batched query (or `JOIN` when cardinality will not explode).
  - **DataLoader / request-scoped coalescing:** Group IDs within a single request/resolver tick and resolve them together.
  - **Projection / denormalization:** Pull only the fields the screen actually needs.
- **Pros:** Dramatically cuts p99 latency and DB QPS on list endpoints.
- **Cons:** Oversized `IN` lists or wide joins can hurt memory or plan stability.
- **Watch-outs:** Watch for ORM lazy-loading traps inside serializers and cap page sizes so batch queries stay bounded.

<div align="center">
  <img src="diagrams/n_plus_1_query_problem.svg" width="1200" />
</div>

<br>

---

## Pagination performance (offset vs keyset)

Deep `OFFSET` forces the database to scan and discard rows before returning your page; keyset (cursor) pagination seeks directly to the boundary.

- **Offset pagination (`LIMIT / OFFSET`):**
  - **How it works:** Sort and scan `OFFSET + LIMIT` rows → throw away the first `OFFSET` rows → return the slice (often materialized in a sort/temp buffer or via index scan).
  - **Pros:** Simple UI controls (jump straight to page 42), stateless URLs, and easy total-page math when paired with counts.
  - **Cons:** `O(N)` work on deep pages, higher I/O and memory spills, plus duplicate or skipped rows when new items insert or delete concurrently.
  - **Watch-outs:** Avoid `COUNT(*)` on every page for huge tables (use estimates, approximate totals, or separate lazy counts); even with an index, deep offsets still visit every skipped entry.
- **Keyset / cursor pagination:**
  - **How it works:** Encode the last seen ordered tuple as a cursor → filter using a strict tuple comparison (for example, `(created_at, id) < (ts, last_id)` for descending order, or expanded `created_at < ts OR (created_at = ts AND id < last_id)` if your planner optimizes disjunctive predicates better) → seek via a matching composite B-tree index → fetch `LIMIT` rows.
  - **Pros:** Steady `O(log N)`-style seek latency regardless of depth, cleaner live feeds, and predictable cache keys.
  - **Cons:** Harder arbitrary page jumps (typically "Next / Prev" or infinite scroll), opaque cursor encoding/versioning, and no native jump-to-N without extra metadata.
  - **Watch-outs:** Always include a unique, immutable tie-breaker (like primary key `id`) in both the `ORDER BY` and composite index so rows with identical timestamps are never skipped or duplicated; beware of mutable sort keys (like `updated_at`) causing items to jump across pages.
- **Practical extras:**
  - **Backward / two-way cursors:** Invert sort direction and predicate (`>`) for "Previous" pages, or keep both `after` and `before` cursors with `has_more` lookahead (`LIMIT + 1`).
  - **Search / relevance feeds:** Ranking by score orBM25/vector similarity is often non-deterministic across updates, so snapshot or page inside the search engine/cache rather than raw SQL keysets.

<div align="center">
  <img src="diagrams/offset_vs_keyset_pagination.svg" width="1200" />
</div>

<br>

---

## Practical addition: Lock contention, timeouts & write amplification

Fast reads still degrade if writers block readers, long transactions hold locks for minutes, or background maintenance multiplies disk I/O.

- **How it works:**
  - **Timeouts & guardrails:** Set `statement_timeout`, `lock_timeout`, and idle-in-transaction timeouts per role or workload → fail fast instead of letting queues pile up → keep transactions short (never hold locks across external HTTP calls, LLM/API round trips, or user prompts).
  - **Lock contention:** Row-level locks (`FOR UPDATE`, `UPDATE`/`DELETE`) and DDL metadata locks (for example, `ACCESS EXCLUSIVE`) can stall dependent reads or migrations → enforce consistent lock-acquisition order across services → use `SKIP LOCKED` for queue-like workers and `NOWAIT` when callers should fail immediately.
  - **Write amplification:** Every insert or update can rewrite more bytes than the logical payload across B-tree page splits, WAL/redo logs, secondary indexes, MVCC dead tuples (needing vacuum/autovacuum), or LSM-tree compaction levels.
- **Pros:** Prevents one slow query, leaked transaction, or index-heavy backfill from cascading into a full outage.
- **Cons:** Tighter timeouts can surface retries on legitimately heavy exports or reports if they are not routed to read replicas or analytical warehouses.
- **Watch-outs:**
  - Monitor blocking trees, lock-wait queues, and deadlocks alongside slow-query logs.
  - Prefer batched updates with pacing/sleep intervals over giant single-statement mutations.
  - Use online or expand-contract DDL (add nullable/defaulted columns safely, backfill in chunks, validate constraints separately) and audit unused secondary indexes on write-heavy tables.

<div align="center">
  <img src="diagrams/locks_timeouts_write_amplification.svg" width="1200" />
</div>
