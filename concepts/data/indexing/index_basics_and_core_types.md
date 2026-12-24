# Index basics and core types

<!--
Covers:
- What an index is and why it speeds up reads but slows down writes
- Dense index: an index entry for every record
- Sparse index: an entry for only some records or blocks, which requires sorted data
- Primary index: on the ordered key field
- Clustered index: table rows physically stored in index order; only one per table
- Non-clustered (secondary) index: a separate structure that points to rows
- Multi-level index
-->

## What an index is and why it speeds up reads but slows down writes

An index is a **separate lookup structure** (most commonly a B+ tree, hash structure, or bitmap) maintained alongside a table so the database can locate matching rows quickly without scanning every page of the table.

- **How it works:** Extract values from the indexed column(s) -> store them in a sorted or hashed structure paired with row/page pointers -> use point lookups or range seeks to narrow down candidates before reading the full rows.
- **Why reads speed up:**
  - **Fewer I/O operations:** Jumps straight to matching pages instead of running a full table scan (`O(log N)` or near `O(1)` vs `O(N)`).
  - **Pre-sorted order:** Satisfies `ORDER BY`, `GROUP BY`, `MIN`/`MAX`, and range predicates (`BETWEEN`, `>`, `<`) without extra sorting steps.
  - **Covering / index-only scans:** When all needed columns sit inside the index, the engine can answer the query without touching the base table at all.
- **Why writes slow down:**
  - **Multi-structure maintenance:** Every `INSERT` must add entries to the table and every index; every `DELETE` must remove or mark entries across all of them.
  - **Conditional update cost:** An `UPDATE` only touches indexes covering modified columns, but still adds overhead across WAL/redo logs, undo/MVCC versions, and locks.
  - **Page splits and amplification:** Out-of-order inserts trigger node splits, rebalancing, write amplification, and extra buffer-pool eviction pressure.
- **Watch-outs:**
  - Avoid over-indexing write-heavy tables; every extra index raises storage cost and lowers sustained write throughput.
  - Keep indexed columns narrow and selective, and verify actual read vs write trade-offs with execution plans and workload metrics.

<div align="center">
  <img src="diagrams/indexes_reads_vs_writes.svg" width="1200" />
</div>

<br>

---

## Dense index

A dense index stores an index entry (search key plus a pointer or row locator) for **every single record** in the underlying table or data file.

- **How it works:** Create one entry per row -> keep entries ordered by the search key -> locate the entry via binary search or tree traversal -> follow its pointer directly to the matching record (or read the entry itself if it already holds the needed value).
- **Sorting flexibility:** Unlike a sparse index, a dense index **does not require** the underlying data file to be physically sorted on the indexed column, which makes it suitable for secondary columns and heap-organized tables.
- **Pros:**
  - **Direct reachability:** Every row has a dedicated entry, so point lookups never need a fallback block scan.
  - **Fast existence checks:** Can answer membership or duplicate checks (such as unique constraints) quickly without scanning data pages.
  - **Works on unsorted data:** A dense index works on unsorted data because the index itself is sorted and keeps a direct pointer to every row, no matter where the row sits in the table.
- **Cons:**
  - **Higher memory and disk cost:** Scales linearly with row count (`O(N)` entries), so wide keys or high-cardinality columns consume substantial RAM and storage.
  - **Heavier write maintenance:** Inserts, deletes, and updates to indexed keys must add, remove, or relocate entries in the index structure.
- **Watch-outs:**
  - Watch the index-to-table size ratio on large tables, so index entries do not evict hot data pages from memory.
  - For very large datasets, dense indexes are rarely kept as a single flat level; in practice, they are paired with multi-level trees (like B+ trees) or combined with sparse upper levels.

<div align="center">
  <img src="diagrams/dense_index.svg" width="1200" />
</div>

<br>

---

## Sparse index

A sparse index stores an index entry (search key plus a pointer or block/page location) for **only some records or data blocks** (for example, the anchor/first key of each block or page) instead of every single row.

- **How it works:** Keep the underlying data file sorted on the indexed key -> store one entry per block/page (or per `k` rows) -> on a lookup, find the largest index key less than or equal to the target -> follow its pointer to that block -> scan sequentially inside the block to locate the exact row.
- **Sorting requirement:** Requires the underlying data to be **physically sorted** (or grouped into ordered blocks) on the indexed column so block boundaries reliably bound where a key can live.
- **Pros:**
  - **Smaller footprint:** Uses far less memory and disk than a dense index, making it easier to keep the index resident in RAM.
  - **Faster scans & lower maintenance:** Fewer entries mean less rebalancing and lower overhead during updates and range scans.
  - **Good fit for append/time-ordered data:** Works naturally with sorted segments, partitions, or block-level min/max metadata (zone maps).
- **Cons:**
  - **Slower point lookups:** Requires an extra intra-block scan after the index seek.
  - **Limited flexibility:** Cannot be used directly as a general-purpose secondary index over unsorted heap rows for arbitrary keys.
- **Watch-outs:**
  - Block/granularity sizing is a trade-off: larger blocks shrink index memory but lengthen sequential scans; smaller blocks tighten lookups at higher memory cost.
  - In modern databases, you rarely see sparse indexes as standalone flat files; instead, they show up as min/max block summaries (like Parquet/Iceberg zone maps or ClickHouse granules) and the upper levels of tree indexes.

<div align="center">
  <img src="diagrams/sparse_index.svg" width="1200" />
</div>

<br>

---

## Primary index

A primary index is an index built on the **ordered key field** of a table or data file, designed to locate rows directly from the attribute that defines how records are primarily organized.

- **How it works:** Order the underlying file or table by the primary/ordering key -> store entries mapping key values (or block anchors) to their physical locations -> perform binary search or tree traversal for fast equality lookups and range scans.
- **Classic theory vs modern engines:**
  - **In textbook file organization:** A primary index sits over a sorted key field (often sparse on blocks, with one entry per data block), whereas a secondary index handles non-ordering attributes.
  - **In modern RDBMSs:** The term is frequently used alongside (or loosely equated with) a **clustered index**, though implementation details differ: MySQL InnoDB stores table rows inside the primary B+ tree, while PostgreSQL stores rows in a heap and backs `PRIMARY KEY` with a unique B-tree index.
- **Pros:**
  - **Fast point and range access:** Minimizes disk seeks when filtering or sorting by the primary key.
  - **Clear identity anchor:** Pairs naturally with uniqueness and foreign-key references from child tables.
  - **Compact upper levels:** Sparse or tree indexes keep lookups only a few hops deep, even as the table grows huge.
- **Cons:**
  - **Single ordering constraint:** You can only enforce one primary ordering on the base records.
  - **Update and split friction:** Changing primary keys or inserting out-of-order keys can trigger page splits, re-indexing, or heavy cascading checks.
- **Watch-outs:**
  - Do not assume "primary index" always means rows are stored in that order on disk; clarify the storage model in interviews.
  - Keep primary keys small, immutable, and free of personal data so every dependent index and foreign key stays lean.

<div align="center">
  <img src="diagrams/primary_index.svg" width="1200" />
</div>

<br>

---

## Clustered index

A clustered index determines the **physical order in which table rows are stored on disk** according to the indexed key, so the index structure and the actual table data live together in one layout.

- **How it works:** Sort and store rows inside the leaf pages of the index (or organize data pages directly by the key) -> seek to the starting key -> read matching rows in contiguous disk blocks.
- **Why only one per table:** A table can only have one physical row arrangement on disk at a time, so there can be at most one clustered index per table.
- **Engine differences to know:**
  - **MySQL InnoDB:** Every table is an index-organized table; the primary key is the clustered index (or a hidden internal key if none is defined).
  - **SQL Server:** You can explicitly choose a `CLUSTERED` index on any column (often the primary key, though not strictly required).
  - **PostgreSQL:** Does not have true persistent clustered indexes; `CLUSTER` rewrites the heap once as a static snapshot and does not maintain that order on future writes.
- **Pros:**
  - **Fast range and ordered scans:** Neighboring keys sit on adjacent pages, minimizing random I/O and avoiding extra sort steps.
  - **No extra row hop for the key:** Reading the clustered key lands directly on the row data.
  - **Strong locality for tenant/time slices:** Composite keys like `(tenant_id, created_at, id)` keep a customer's recent records together.
- **Cons:**
  - **Page splits and fragmentation:** Random keys (such as UUIDv4) force frequent splits, wasted page space, and slower inserts.
  - **Heavy updates on the key:** Updating a clustered key can move the whole row, causing extra I/O and secondary-index churn.
  - **Wider secondary indexes:** In InnoDB, secondary indexes point to rows using the primary key, so a big primary key makes every other index bigger too.
- **Watch-outs:**
  - Prefer narrow, monotonic, rarely updated keys (like `BIGINT` or time-ordered IDs such as UUIDv7/ULID) for clustered layouts.
  - Periodically monitor index fragmentation and fill factor on high-churn (heavy writes and updates) tables.

<div align="center">
  <img src="diagrams/clustered_index.svg" width="1200" />
</div>

<br>

---

## Non-clustered (secondary) index

A non-clustered (secondary) index is a **separate lookup structure** from the main table rows that keeps indexed column values sorted alongside a pointer (row locator) back to the actual record.

- **How it works:** Traverse the secondary index tree -> read the row locator (a physical tuple/block pointer like `ctid` in heap-organized engines, or the primary key in clustered engines like InnoDB) -> perform a lookup on the main table to fetch the remaining columns (often called a bookmark lookup, heap fetch, or table seek).
- **Multiple per table:** Because it does not dictate how rows are physically arranged on disk, a table can have many non-clustered indexes across different columns or composite combinations.
- **Engine differences to know:**
  - **Heap-organized tables (for example, PostgreSQL):** Secondary B-tree leaf entries point directly to tuple locations (`ctid`), and `INDEX ONLY SCAN` still checks visibility maps before skipping the heap.
  - **Clustered tables (for example, MySQL InnoDB):** Secondary index leaf entries store the **primary key** rather than a raw page offset, so row movements from page splits do not immediately invalidate every secondary pointer, though secondary lookups still require an extra trip through the primary key tree..
- **Pros:**
  - **Flexible query acceleration:** Lets you speed up lookups on `email`, `status`, `(tenant_id, created_at)`, or foreign keys without altering the table's primary layout.
  - **Covering / included columns:** Adding extra projected columns (such as `INCLUDE` in PostgreSQL/SQL Server) can satisfy queries directly from the secondary index and avoid the extra table hop.
  - **Targeted selectivity:** Works well with partial indexes (for example, only active or pending rows) to keep memory usage tight.
- **Cons:**
  - **Extra hop (random I/O):** Non-covering queries that match many rows can trigger heavy random reads, causing the planner to fall back to a sequential/table scan.
  - **Write amplification:** Every `INSERT`, `DELETE`, or `UPDATE` touching indexed columns must maintain the secondary index and absorb lock/WAL overhead.
  - **Pointer width tax:** In clustered engines, a wide primary key (such as a random UUID) gets duplicated into every secondary index.
- **Watch-outs:**
  - Watch for overlapping indexes (for example, `(a, b)` often makes a standalone `(a)` index redundant for prefix lookups).
  - Check query plans (`EXPLAIN` with buffers/I/O metrics) to see if the database actually does an index-only scan or still pays for a second table lookup.

<div align="center">
  <img src="diagrams/nonclustered_index.svg" width="1200" />
</div>

<br>

---

## Multi-level index

A multi-level index stacks index layers into a **tree-like hierarchy** so that when a single-level index grows too big for fast searching or memory, lookups only have to inspect a small number of levels from top to bottom.

- **How it works:** Base data blocks or rows -> Level-1 index (usually sparse over data blocks) -> Level-2 index (sparse over Level-1 entries) -> higher levels up to a root -> traverse top-down in a few page reads, then scan or fetch the target row.
- **Why it is needed:** A flat single-level index can still become large enough that binary search or disk reads degrade; adding levels shrinks each upper tier by grouping keys into fixed-size blocks (fan-out).
- **Modern evolution (B+ trees):** In real relational engines, B+ trees generalize multi-level indexes with balanced height, high fan-out (hundreds of keys per node), and linked leaf pages for fast sequential range scans.
- **Pros:**
  - **Shallow, predictable lookup depth:** Height grows logarithmically (`log_fanout(N)`), so billions of rows often take only 3 to 5 page hops.
  - **Better memory utilization:** Upper index levels stay compact and are much more likely to remain pinned in the buffer pool.
  - **Efficient range traversal:** Leaf-level linkages (in B+ trees) let scans walk adjacent ranges without climbing back up the tree.
- **Cons:**
  - **Extra write and split overhead:** Inserting or deleting keys can propagate splits, merges, or pointer updates across multiple levels.
  - **Concurrency & latch contention:** High-write hot spots can create contention on upper/root nodes or rightmost append pages.
  - **Space amplification:** Internal pointers, fill factors, and page slack add overhead beyond raw data size.
- **Watch-outs:**
  - High fan-out matters more than raw key length; wide composite keys reduce how many entries fit per page and can push tree height up.
  - Monitor buffer-pool hit ratios and page splits during bulk loads or out-of-order key inserts.

<div align="center">
  <img src="diagrams/multilevel_index.svg" width="1200" />
</div>

<br>

---

## Practical addition: Covering indexes, composite order & write hygiene

Knowing the basic index types helps in interviews, while day-to-day database performance comes down to **matching real query shapes to index layout** and keeping write overhead under control.

- **Covering indexes (index-only scans):**
  - **What it is:** An index that contains every column a query needs to filter, sort, and return, so the database can answer the query straight from the index without jumping back to the main table.
  - **How it works:** Put your filter and sort columns in the index key -> attach extra read-only display columns using `INCLUDE (...)` (in PostgreSQL and SQL Server) or as trailing key columns (in MySQL) -> the planner performs an **Index-Only Scan** instead of a second table lookup.
  - **Pros:** Cuts random I/O sharply, lowers p99 latency on hot list/API endpoints, and keeps base table pages cooler in memory.
  - **Cons:** Makes the index wider on disk and in the buffer pool, and still adds update overhead whenever any included column changes.
  - **Watch-outs:** In PostgreSQL, an Index-Only Scan still relies on the **visibility map** to confirm rows are visible to your transaction; on tables with heavy churn and lagging autovacuum, you may still see extra heap fetches.

- **Composite index ordering (the ESR rule):**
  - **What it is:** When indexing multiple columns together (for example, `(tenant_id, status, created_at)`), the **left-to-right column order** decides which queries can actually use the index.
  - **The leftmost prefix rule:** An index on `(a, b, c)` can serve lookups on `(a)`, `(a, b)`, and `(a, b, c)`, but generally cannot efficiently serve lookups that only filter on `(b)` or `(c)`.
  - **ESR ordering guide:**
    - **Equality (`E`) first:** Columns filtered with `=` (such as `tenant_id = ?` or `status = 'ACTIVE'`) narrow the search space cleanly.
    - **Sort (`S`) next:** Columns used in `ORDER BY` (such as `created_at DESC`) let the database read rows already in order and skip an expensive sort step.
    - **Range (`R`) last:** Inequality predicates (`>`, `<`, `BETWEEN`) stop exact ordering for any column that follows them, so place range columns at the end (note: if the same column is used for both range and sort, it stays in the shared trailing spot).
  - **Example:** For `WHERE tenant_id = ? AND status = ? AND total > 100 ORDER BY created_at DESC`, placing `(tenant_id, status, created_at, total)` avoids a sort step compared to `(tenant_id, status, total, created_at)`.

- **Partial & expression indexes:**
  - **Partial (filtered) indexes:** Index only the subset of rows you actually query frequently (for example, `CREATE INDEX ... ON jobs (created_at) WHERE status = 'PENDING'`).
    - **Why it helps:** Keeps the index tiny, speeds up reads on active/hot rows, and skips index writes for completed or archived rows.
  - **Expression (functional) indexes:** Index a computed expression directly (for example, `ON users (LOWER(email))`) so queries do not accidentally disable index usage by wrapping the column in a function.

- **Write hygiene & index maintenance:**
  - **Drop redundant and unused indexes:** An index on `(a, b)` usually already covers simple prefix lookups on `(a)`. Audit index usage counters (such as `pg_stat_user_indexes` in PostgreSQL) and remove dead indexes that only burn RAM and write I/O.
  - **Avoid over-indexing write-heavy tables:** On logs, events, or high-churn transactional tables, keep only the indexes tied to real, measured queries.
  - **Watch fill factor and bloat:** On tables with frequent updates, leaving modest free space per page (fill factor) can reduce page splits and keep indexes healthier between maintenance runs.
  - **Build safely in production:** Use non-blocking creation (such as `CREATE INDEX CONCURRENTLY` in PostgreSQL or online DDL in MySQL) so you do not stall live reads and writes with heavy locks.
  - **Verify, do not guess:** Always check `EXPLAIN (ANALYZE, BUFFERS)` (on safe reads) before and after adding an index to confirm fewer buffer reads and lower execution time.

<div align="center">
  <img src="diagrams/practical_indexing.svg" width="1200" />
</div>
