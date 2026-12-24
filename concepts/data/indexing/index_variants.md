# Index variants

<!--
Covers:
- Unique index
- Composite (multi-column) index and the leftmost-prefix rule
- Covering index (index-only scan)
- Partial / filtered index
- Functional / expression index
- Full-text index
- Postgres index types: GIN, GiST, BRIN
- ClickHouse sparse primary index, granules, skip indexes (relevant to your work)
-->

Beyond standard single-column B-tree indexes, modern databases offer specialized index variants built for **uniqueness, multi-column queries, semi-structured data, full-text search, and massive analytical scans**.

## Unique index

A unique index enforces that **no two rows share the same value** (or combination of values) in the indexed column(s), while also accelerating lookups on those columns.

- **How it works:** Before committing an `INSERT` or `UPDATE`, the database checks the unique index structure for an existing matching key → if a duplicate exists, it rejects the write with a constraint error → if not, it writes both the row and the index entry.
- **How it handles `NULL` values:**
  - By default in **PostgreSQL** and **MySQL InnoDB**, multiple `NULL` values are allowed because `NULL` is treated as "unknown" rather than equal to another `NULL`.
  - In **PostgreSQL 15+**, you can explicitly enforce a single `NULL` using `UNIQUE NULLS NOT DISTINCT` when needed.
  - In **SQL Server**, a standard unique index allows only one `NULL` unless you use a filtered index (`WHERE col IS NOT NULL`).
- **Pros:**
  - **Bulletproof data integrity:** Guarantees uniqueness at the database layer even under heavy concurrent requests (far safer than an application-level "check-then-insert" race condition).
  - **Fast point lookups:** Ideal for `email`, `username`, `idempotency_key`, or external transaction IDs.
- **Cons:**
  - **Write overhead and lock checks:** Every insert or key update must check for duplicates and hold brief uniqueness locks.
  - **Soft-delete friction:** If you keep deleted rows in the same table (`is_deleted = true`), a plain unique index on `email` blocks a user from re-registering with the same email (solve this with a partial unique index `WHERE is_deleted = false`).
- **Watch-outs:**
  - Keep a `UNIQUE` index on business identifiers like `idempotency_key` or `email`, even when using a surrogate primary key (`id`).
  - Handle unique violation errors gracefully in application code for retries and idempotent APIs.

<div align="center">
  <img src="diagrams/unique_index.svg" width="1200" />
</div>

<br>

---

## Composite (multi-column) index and the leftmost-prefix rule

A composite index stores **two or more columns together in a single sorted structure**, ordered left to right by the column list you define.

- **How it works:** Rows are sorted first by column `A` → ties in `A` are sorted by column `B` → ties in `(A, B)` are sorted by column `C`.
- **The leftmost-prefix rule:**
  - An index on `(tenant_id, status, created_at)` can efficiently serve:
    - `WHERE tenant_id = ?`
    - `WHERE tenant_id = ? AND status = ?`
    - `WHERE tenant_id = ? AND status = ? AND created_at > ?`
  - It **cannot** efficiently serve a query that skips the leading column (such as `WHERE status = ?` or `WHERE created_at > ?` alone), because `status` and `created_at` are only sorted *within* each `tenant_id`.
- **Practical ordering guide (ESR rule):**
  - **Equality (`E`) first:** Columns filtered with `=` narrow the range immediately.
  - **Sort (`S`) next:** Columns used in `ORDER BY` let the database read rows already in order and avoid a sort step.
  - **Range (`R`) last:** Inequalities (`>`, `<`, `BETWEEN`) stop exact ordering for any columns that come after them.
- **Pros:**
  - Serves multiple query shapes from one index instead of maintaining several separate single-column indexes.
  - Great for multi-tenant isolation (for example, putting `tenant_id` first) and cursor/keyset pagination (for example, `(tenant_id, created_at, id)`).
- **Cons:**
  - Wider keys reduce tree fan-out (fewer keys fit per page), which increases index size and memory usage.
  - A wrong column order can quietly make the database skip the index, forcing a slow full scan or an extra sort.
- **Watch-outs:**
  - In PostgreSQL, the planner can sometimes combine two single-column indexes via a **BitmapAnd**, but a well-ordered composite index is usually faster and uses less memory on hot paths.
  - If an index on `(a, b)` exists, a separate index on `(a)` is often redundant for reads while still doubling write cost.

<div align="center">
  <img src="diagrams/composite_index.svg" width="1200" />
</div>

<br>

---

## Covering index (index-only scan)

An index is **covering** for a particular query if it contains all the columns that query needs (to filter, join, sort, and return), so the database can answer it directly from the index without jumping back to the table. By comparison, an index containing multiple columns is a **composite index**.

- **How covering vs composite relate:** They are query-shaped concepts rather than separate storage engines. A covering index is often a composite index (or a single-column index with `INCLUDE`), because real queries usually touch more than one column:
  - Composite, **not** covering: `INDEX (tenant_id, status)` for `SELECT id, total FROM orders WHERE tenant_id = 1 AND status = 'PAID'` (still needs `id` and `total` from the table).
  - Covering, **not** composite: `INDEX (email)` for `SELECT email FROM users WHERE email = 'a@b.com'` (only one column, already covers the query).
  - Both: `INDEX (tenant_id, status) INCLUDE (total)` for `SELECT total FROM orders WHERE tenant_id = 1 AND status = 'PAID'`.
- **How it works:** Put search and sort columns in the index key → attach extra read-only display columns via `INCLUDE (...)` (in PostgreSQL and SQL Server) or trailing key columns (in MySQL) → the engine runs an **Index-Only Scan** instead of a second table lookup.
- **Why `INCLUDE` is useful:** Included columns stay only in the leaf pages, not the upper tree nodes, keeping tree navigation compact while still covering the query.
- **Pros:**
  - Eliminates random I/O from bookmark/heap lookups, cutting p99 latency on high-QPS list endpoints and dashboards.
  - Keeps hot reads in memory even when the full table is much larger than RAM.
- **Cons:**
  - Increases index size on disk and in the buffer pool.
  - Adds write overhead whenever any key or included column changes.
- **Watch-outs:**
  - In **PostgreSQL**, an Index-Only Scan still checks the **visibility map** to confirm row visibility; heavy churn with lagging `autovacuum` increases `Heap Fetches` in `EXPLAIN ANALYZE`.
  - Keep `INCLUDE` narrow to the small set of columns needed by critical hot queries.
<div align="center">
  <img src="diagrams/covering_index.svg" width="1200" />
</div>

<br>

---

## Partial / filtered index

A partial (or filtered) index is an index built only on **rows that match a `WHERE` condition**, leaving out the rest of the table. By comparison, a standard index covers every row in the table, and a composite index indexes multiple columns together.

- **How partial vs standard/composite relate:** Partiality is a row-scope filter, not a replacement for single-column or composite indexes—a partial index can be single-column or composite:
  - Standard, **not** partial: `CREATE INDEX idx_jobs_created ON jobs (created_at)` (indexes every row, including millions of finished jobs).
  - Partial & single-column: `CREATE INDEX idx_jobs_pending ON jobs (created_at) WHERE status = 'PENDING'` (indexes only pending rows).
  - Partial & composite: `CREATE UNIQUE INDEX idx_users_active_email ON users (tenant_id, email) WHERE deleted_at IS NULL` (combines multi-column ordering with active-row filtering).
- **How it works:** Define the index with a `WHERE` predicate → the database only inserts/updates index entries for rows matching that condition → queries whose `WHERE` clause matches or implies the predicate can use the compact index.
- **Common real-world uses:**
  - **Queue / job tables:** Index only `'PENDING'` or `'RETRYING'` rows while ignoring completed history.
  - **Soft deletes & idempotency:** Enforce uniqueness only on active records (`WHERE deleted_at IS NULL`).
  - **Exception tracking:** Index rare states like `WHERE error_code IS NOT NULL`.
- **Pros:**
  - Substantially smaller disk and buffer-pool footprint than a full-table index.
  - Lower write overhead because changes to excluded rows skip the index completely.
- **Cons:**
  - Only usable when the query filter explicitly matches or is logically implied by the index predicate.
  - Updates that flip a row across the predicate boundary (for example, `'PENDING'` → `'DONE'`) still require index maintenance.
- **Watch-outs:**
  - Verify planner usage with parameterized queries—generic plans or mismatched predicates can cause the optimizer to ignore the partial index.
  - Keep the predicate consistent with application query filters so the planner can prove implication.

<div align="center">
  <img src="diagrams/partial_filtered_index.svg" width="1200" />
</div>

<br>

---

## Functional / expression index

A functional (or expression) index stores the **result of an expression or function** rather than the raw column value, so queries that transform a column can still use an index seek.

- **How it works:** Instead of indexing `email`, you index `LOWER(email)` (for example, `CREATE INDEX idx_users_email_lower ON users (LOWER(email))`). When a query runs `WHERE LOWER(email) = 'jay@example.com'`, the planner matches the expression directly.
- **Common real-world uses:**
  - Case-insensitive lookups (`LOWER(email)`, `UPPER(sku)`).
  - Extracting fields from JSON payloads (`(payload→>'order_id')`).
  - Normalized date buckets or computed sort keys (`COALESCE(updated_at, created_at)`).
- **Pros:**
  - Fixes un-sargable query patterns where wrapping a column in a function normally forces a full table scan.
  - Avoids duplicating derived values as separate columns in your table.
- **Cons:**
  - The query must write the **exact same expression** (matching function, casts, and collation) for the planner to use it.
  - Adds CPU cost on every `INSERT` and relevant `UPDATE` to evaluate the expression.
- **Watch-outs:**
  - The expression must be **immutable** (its output cannot change over time or depend on session settings like time zone); for example, casting `timestamptz` to `date` depends on time zone and is not safely immutable without pinning a zone.
  - For engines that prefer simpler syntax or frequent reads across tools, a **stored generated column** with a normal index can sometimes be easier to read and maintain.

<div align="center">
  <img src="diagrams/functional_expression_index.svg" width="1200" />
</div>

<br>

---

## Full-text index

A full-text index is built for **searching words, phrases, and relevance inside free-form text** (such as product titles, descriptions, articles, or logs), where `LIKE '%term%'` fails at scale.

- **How it works:** Text is broken into tokens (**tokenization**) → common noise words like `"the"` and `"and"` are often dropped (**stop words**) → words are reduced to root forms like `"running"` → `"run"` (**stemming**) → stored in an **inverted index** mapping each normalized term to the list of documents (and word positions) containing it.
- **Why it beats `LIKE '%keyword%'`:** A B-tree only supports prefix matching (`LIKE 'abc%'`). An inverted index jumps directly to documents containing any word regardless of where it appears, supports boolean logic (`AND`, `OR`, `NOT`), phrase matching, and **relevance ranking** (for example, TF-IDF / BM25 or `ts_rank` in PostgreSQL).
- **Pros:**
  - Fast keyword search across large text fields without scanning every row.
  - Handles linguistic variations (plurals, verb tenses) and relevance scoring out of the box.
- **Cons:**
  - Larger storage footprint and heavier write/merge cost than simple B-tree indexes.
  - Typically slower than a dedicated search engine (like Elasticsearch or OpenSearch) for complex faceting, fuzzy typo tolerance at huge scale, or heavy distributed scoring.
- **Watch-outs:**
  - In **PostgreSQL**, pair `tsvector` (either as a generated column or expression) with a **GIN** index for fast reads.
  - Watch out for stop words and stemming surprises on exact identifiers (like SKUs, error codes, or brand names), where exact or trigram indexes work better.

<div align="center"><img src="diagrams/full_text_inverted_index.svg" width="1000" /></div><br>

<div align="center">
  <img src="diagrams/full_text_index.svg" width="1200" />
</div>

<br>

---

## Postgres index types

Beyond the default **B-tree**, PostgreSQL provides specialized index architectures designed for complex data types, multi-value fields, and huge time-ordered tables.

| Index type | How it works | Best for | Trade-offs / Watch-outs |
| :--- | :--- | :--- | :--- |
| **B-tree** (default) | Balanced multi-level sorted tree | Equality (`=`), ranges (`<`, `>`, `BETWEEN`), `ORDER BY`, `UNIQUE`, prefix `LIKE 'abc%'` | Poor for `JSONB` containment, arrays, or leading wildcards (`LIKE '%abc'`) |
| **GIN** (Generalized Inverted Index) | Inverted map from each element/token to a posting list of row IDs | `JSONB` (`@>`, `?`), arrays (`&&`, `@>`), full-text search (`tsvector`), trigram substring search (`pg_trgm`) | **Fast reads, slower writes** (uses a `fastupdate` pending list that can cause periodic latency spikes when flushed) |
| **GiST** (Generalized Search Tree) | Balanced tree of bounding shapes/ranges (lossy checks + recheck) | Geospatial (`PostGIS` geometry/geography), range overlaps (`daterange`, `int4range` with `&&`), exclusion constraints, nearest-neighbor (`<→`) | Faster to update than GIN for dynamic data, though slightly slower than GIN for exact text/array containment lookups |
| **BRIN** (Block Range Index) | Stores only `min` and `max` values per block range (e.g., every 128 pages) | Huge append-only, naturally ordered tables (event logs, timestamps, monotonic IDs) | **Tiny footprint** (often kilobytes vs gigabytes), fast writes; **ineffective** if data is randomly scattered across disk blocks |

- **Practical rule of thumb:** Start with **B-tree** for normal columns, use **GIN** for JSON/arrays/full-text, use **GiST** for spatial or overlapping ranges, and use **BRIN** for massive time-ordered logs where physical correlation is high.

<div align="center">
  <img src="diagrams/postgres_index_types.svg" width="1200" />
</div>

<br>

---

## ClickHouse sparse primary index, granules, skip indexes (relevant to your work)

ClickHouse is built on a **MergeTree** columnar engine designed for massive analytical scans rather than single-row OLTP updates. Its indexing model is very different from PostgreSQL or MySQL.

- **Sparse primary index (one mark per granule):**
  - **How it works:** Data parts are physically sorted on disk by the `ORDER BY` key → rows are sliced into logical chunks called **granules** (default **8,192 rows** per granule) → the primary index (`primary.idx`) stores **only the first key value of each granule**, not every row.
  - **Why it is so fast:** Because it holds only 1 entry per 8,192 rows, the entire primary index easily fits in RAM even for tables with billions of rows.
  - **Important nuance:** In ClickHouse, the `PRIMARY KEY` **does not enforce uniqueness** (duplicates are allowed unless handled by a specialized engine or deduplication logic); it strictly defines the sparse index prefix of `ORDER BY`.
- **Granules and marks (`*.mrk2` / `*.mrk3`):**
  - A **granule** is the smallest indivisible unit ClickHouse reads from disk when scanning a column.
  - A **mark file** acts as the bridge between the granule number found in `primary.idx` and the exact compressed block offset inside each column's data file (`*.bin`).
  - **Query flow:** Check `primary.idx` via binary search → identify candidate granule ranges → jump straight to those byte offsets via the mark files → decompress and filter only those granules.
- **Data skipping indexes (secondary indexes in ClickHouse):**
  - When a query filters on a column that is **not** at the front of `ORDER BY`, ClickHouse can use **data skipping indexes** to test blocks of granules (defined by `GRANULARITY`, e.g., every 4 or 8 granules) and skip any block guaranteed *not* to match.
  - **Common skip index types:**
    - `minmax`: Stores the minimum and maximum value per block; ideal for loosely correlated numbers or timestamps.
    - `set(max_rows)`: Stores distinct values per block (up to `max_rows`); good for low-to-medium cardinality columns.
    - `bloom_filter` / `ngrambf_v1` / `tokenbf_v1`: Probabilistic filters that let ClickHouse say "definitely not in this block" for high-cardinality IDs, substring checks, or tokenized text.
- **How to design `ORDER BY` well in ClickHouse:**
  - **Order columns from lower to higher cardinality** for strong compression and filtering when queries share those prefixes (for example, `(tenant_id, event_date, sku)` rather than `(sku, event_date, tenant_id)`).
  - Always put the **most frequently filtered equality/partition columns** near the front of `ORDER BY`.
- **Watch-outs:**
  - Skip indexes only prune **blocks of granules**, not individual rows; if matching values are evenly scattered across every granule (like random UUIDs), a skip index will not skip much and just wastes disk and insert CPU.
  - If a query needs single-row point lookups at high QPS, pair ClickHouse with an OLTP store or cache, or use a **Projection** (an alternate sort order stored alongside the table) when a second query pattern truly dominates.

<div align="center">
  <img src="diagrams/clickhouse_sparse_index.svg" width="1200" />
</div>

<br>

---

## Practical additions: Choosing the right index & extra specialized variants

- **Hash index (brief note):**
  - Supports **equality (`=`) only** (no ranges, no `ORDER BY`, no prefix matching). Fast for exact point lookups, though modern B-trees are usually close enough in speed and far more versatile.
- **Quick decision cheat sheet:**
  - **Unique business key / idempotency** → `UNIQUE` index (or partial unique if soft-deleted).
  - **Multi-filter + sort API query** → Composite B-tree ordered with **ESR** (`Equality → Sort → Range`).
  - **Avoid extra heap/table fetches on hot reads** → Covering index (`INCLUDE`).
  - **Hot subset of a huge table (e.g., active jobs)** → Partial / filtered index.
  - **Query wraps column in `LOWER()` or JSON path** → Functional / expression index.
  - **Keyword search & ranking inside text** → Full-text inverted index (GIN in Postgres).
  - **JSONB / array containment in Postgres** → `GIN`.
  - **Huge append-only time-series in Postgres** → `BRIN`.
  - **Billions of rows in ClickHouse analytics** → Sorted `ORDER BY` + sparse primary index + targeted skip indexes (`minmax`, `bloom_filter`, `set`).

<div align="center">
  <img src="diagrams/index_decision_cheat_sheet.svg" width="1200" />
</div>
