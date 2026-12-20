# Queries and joins

<!--
Covers:
- Joins: inner, left, right, full, cross, self; join algorithms (nested loop, hash join, merge join)
- Views vs materialized views
- Stored procedures, triggers
-->

SQL queries are easiest to master when you separate **logical execution order** (what the engine evaluates first) from **write order**, and pair join types with the physical algorithms that execute them.

- **Logical evaluation flow:** `FROM` / `JOIN` → `WHERE` → `GROUP BY` / `ROLLUP` / `CUBE` / `GROUPING SETS` → `HAVING` → `QUALIFY` (window filters) → `SELECT` / `DISTINCT` → `ORDER BY` → `LIMIT` / `OFFSET` / `FETCH`.
- **Practical addition (SARGability & pruning):** Wrapping indexed columns in functions (`WHERE LOWER(email) = ...`) or mixing incompatible types often kills index seeks and partition pruning.

## Joins

Joins combine rows from two or more sources based on a predicate; **self-join** is just joining a table to itself using aliases (not a separate SQL keyword).

| Join type | What stays in the result | Typical use case | Watch-outs |
| :--- | :--- | :--- | :--- |
| `INNER JOIN` (`JOIN`) | Only matching rows from both sides | Orders with valid customers | Drops orphan rows silently |
| `LEFT [OUTER] JOIN` | All left rows + matched right (`NULL`s if unmatched) | Users with optional profiles | Filters on right table in `WHERE` turn it into an inner join |
| `RIGHT [OUTER] JOIN` | All right rows + matched left (`NULL`s if unmatched) | Mirror of left join (often rewritten as `LEFT JOIN`) | Harder to read than flipping table order |
| `FULL [OUTER] JOIN` | All rows from both sides, matched where possible | Reconciliation / diffing two feeds | Huge outputs if both sides have many unmatched keys |
| `CROSS JOIN` | Cartesian product (every left × right pair) | Date spines, matrix grids | Row explosion (`N × M`); usually needs a filter |
| Self-join | Table joined to itself via aliases | Org charts, manager/employee pairs, adjacent rows | Duplicate alias bugs; prefer window `LAG`/`LEAD` for sequences |
| `NATURAL JOIN` | Equi-join on all identically named columns | Rarely used in prod | Breaks silently when a new column with the same name is added |
| `LATERAL` | Correlated subquery/table function per left row | Top-N per group, JSON/array expansion | Can become N+1 style work without indexes or pruning |
| `ASOF JOIN` | Nearest match in time/ordered key (Snowflake/analytics) | Quotes matched to trades | Requires clear ordering semantics and tie-breaking |

### Join predicates & algorithms

- **Join conditions:** Use `ON` for explicit predicates; `USING (col)` merges shared key columns cleanly; `LATERAL` lets the right side reference columns already exposed on the left.
- **Nested Loop Join:** For each outer row, scan matching inner rows (fast when inner side is tiny or indexed; `O(N*M)` otherwise).
- **Hash Join:** Build an in-memory hash table on the smaller input, then probe with the larger input (great for large unsorted equi-joins; watch memory spills to disk).
- **Merge Join:** Sort both inputs on the join key (or read pre-sorted indexes) and zip-merge in one pass (great for huge pre-sorted sets or range/inequality conditions).

<div align="center">
  <img src="diagrams/sql_joins.svg" width="1200" />
</div>

<br>

---

## Views vs materialized views

A **view** is a saved query definition; a **materialized view** stores a precomputed snapshot of that query on disk.

- **Standard view (`VIEW`):**
  - **How it works:** Rewrites/inlines the underlying SQL at query time → reads fresh base data → no extra storage copy.
  - **Pros:** Always up to date; zero refresh lag; good for access control or simplifying joins.
  - **Cons:** Repeats compute on every query; nested views can hide expensive plans.
  - **Watch-outs:** Check `EXPLAIN`-views do not automatically cache results.
- **Materialized view (`MATERIALIZED VIEW`):**
  - **How it works:** Computes and persists results upfront → serves fast reads from stored blocks → updates via full, incremental, or background refresh depending on engine.
  - **Pros:** Predictable, low-latency reads for heavy aggregations or joins.
  - **Cons:** Stale between refreshes; extra storage and refresh-job maintenance.
  - **Watch-outs:** Verify refresh semantics (locking, concurrency, incremental support) before using it for near-real-time dashboards.
- **Practical addition (Semantic / reporting layer):** Keep base views thin for contracts, use materialized views for repeated rollups, and push raw-to-curated transformations into scheduled ELT/table models when you need lineage and tests.
  - **How it works:** Expose stable column names, types, and PII masking in thin views → materialize heavy joins or recurring aggregates in scheduled tables/materialized views → run incremental or full-refresh ELT models (for example, dbt/Airflow/Spark/Iceberg) with freshness checks, row-count/null assertions, and column-level lineage before BI tools hit them.
  - **Pros:** Decouples dashboards from underlying schema renames, keeps interactive query latency predictable, and makes metric definitions auditable across teams.
  - **Cons:** Adds layer sprawl, refresh-schedule drift, and coordination overhead when a metric formula changes in one place but not another.
  - **Watch-outs:** Watch out for "view-on-view" chains that hide full table scans, verify whether BI filters push down past computed columns, and document which layer owns SLAs versus freshness.

<div align="center"><img src="diagrams/views_vs_materialized_views.svg" width="1200" /></div><br>

## Stored procedures, triggers

Procedural database objects put logic *inside* the database engine instead of the application tier.

- **Stored procedures:**
  - **How it works:** Predefined SQL/procedural blocks (parameters, branching, loops, transactions) stored in the DB and invoked via `CALL` / `EXEC`.
  - **Pros:** Encapsulates multi-step DB workflows, reduces network chattiness, centralizes DB-side guards.
  - **Cons:** Harder to unit-test, version, and diff than app code; can create vendor lock-in and opaque CPU load.
  - **Watch-outs:** Avoid burying business rules or external calls inside procedures where observability is weak.
- **Triggers:**
  - **How it works:** Event-driven hooks (`BEFORE`/`AFTER`/`INSTEAD OF` on `INSERT`, `UPDATE`, `DELETE`, per row or statement) that fire automatically.
  - **Pros:** Enforces invariants or audit trails even if multiple services write to the table.
  - **Cons:** Hidden side effects, surprise lock contention, recursive trigger loops, and slow bulk loads.
  - **Watch-outs:** Prefer explicit application/outbox/CDC pipelines for cross-system side effects; keep triggers tiny and deterministic.

<div align="center">
  <img src="diagrams/stored_procedures_triggers.svg" width="1200" />
</div>

<br>

---

## SQL Keyword Reference (17 Groups)

Standard ANSI/SQL keywords plus common Snowflake and PostgreSQL extras-quick scanning guide for interviews and daily queries.

### 1. Querying
- `SELECT` (columns to return), `DISTINCT` (deduplicate rows), `ALL` (keep duplicates, default), `AS` (alias), `FROM` (source), `WHERE` (row filter).

### 2. Grouping
- `GROUP BY` (group rows), `HAVING` (filter after aggregation), `ROLLUP` (hierarchical subtotals), `CUBE` (all dimension combinations), `GROUPING SETS` (custom subtotal sets), `GROUP BY ALL` (group by all non-aggregate columns; Snowflake).

### 3. Sorting and limiting
- `ORDER BY` (sort), `ASC` / `DESC` (direction), `NULLS FIRST` / `NULLS LAST` (null placement), `LIMIT` (cap rows), `OFFSET` (skip rows), `TOP` (first N rows), `FETCH NEXT ... ROWS ONLY` (ANSI limit), `QUALIFY` (filter window-function output).

### 4. Joins
- `JOIN` / `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL JOIN`, `OUTER` (optional keyword), `CROSS JOIN`, `NATURAL JOIN`, `ON` (predicate), `USING` (shared column), `LATERAL` (correlated right-side evaluation), `ASOF JOIN` (nearest ordered/time match; Snowflake).

### 5. Logical
- `AND` (both true), `OR` (either true), `NOT` (negates boolean).

### 6. Comparison
- `=`, `<>` / `!=` (not equal), `<`, `>`, `<=`, `>=`.

### 7. Range and list
- `IN` (membership), `NOT IN` (watch out: evaluates to unknown/empty-match traps if the list contains `NULL`), `BETWEEN ... AND` (inclusive bounds).

### 8. Pattern matching
- `LIKE` (`%` any sequence, `_` single char), `ILIKE` (case-insensitive), `RLIKE` / `REGEXP` (regex match), `ESCAPE` (literal wildcard escape).

### 9. NULL handling
- `NULL` (unknown/missing), `IS NULL`, `IS NOT NULL`, `IS DISTINCT FROM` (NULL-safe inequality), `COALESCE` (first non-NULL), `NULLIF` (returns `NULL` if equal), `NVL` / `IFNULL` (two-arg fallback).

### 10. Conditionals
- `CASE`, `WHEN`, `THEN`, `ELSE`, `END`, `IFF` (inline conditional), `DECODE` (compact equality mapping), `GREATEST` / `LEAST` (row-wise min/max across expressions).

### 11. Subqueries and CTEs
- `WITH` (Common Table Expression), `RECURSIVE` (self-referencing CTE for trees/graphs), `CONNECT BY` / `START WITH` / `PRIOR` (hierarchical traversal syntax; Snowflake/Oracle).

### 12. Subquery predicates
- `EXISTS` (any row returned), `NOT EXISTS` (no rows returned; often safer than `NOT IN` with NULLs), `ANY` / `SOME` (matches at least one), `ALL` (matches every value).

### 13. Set operators
- `UNION` (combine + deduplicate), `UNION ALL` (combine + keep all), `INTERSECT` (shared rows), `EXCEPT` / `MINUS` (left minus right).

### 14. Functions
- **Aggregates:** `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `COUNT_IF`, `LISTAGG`, `ARRAY_AGG`, `MEDIAN`.
- **Window clauses:** `OVER`, `PARTITION BY`, `ROWS` / `RANGE` (frame mode), `UNBOUNDED PRECEDING`, `CURRENT ROW`, `FOLLOWING` (frame bounds).
- **Window functions:** `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, `LAG` / `LEAD`, `FIRST_VALUE` / `LAST_VALUE`.

### 15. Changing data (DML)
- `INSERT INTO`, `VALUES`, `INSERT OVERWRITE` (replace target contents), `UPDATE`, `SET`, `DELETE FROM`, `TRUNCATE` (fast wipe without per-row undo logs), `MERGE INTO` (upsert/sync), `WHEN MATCHED` / `WHEN NOT MATCHED`, `RETURNING` (return mutated rows; PostgreSQL).

### 16. Structure and constraints (DDL)
- **Objects:** `CREATE`, `ALTER`, `DROP`, `RENAME`, `OR REPLACE`, `IF EXISTS` / `IF NOT EXISTS`, `TABLE`, `VIEW`, `MATERIALIZED VIEW`, `SCHEMA`, `DATABASE`, `INDEX`, `TEMPORARY`, `CLONE`, `UNDROP`, `COMMENT`.
- **Constraints:** `PRIMARY KEY`, `FOREIGN KEY`, `REFERENCES`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`, `IDENTITY` / `AUTOINCREMENT`, `ON DELETE CASCADE`.

### 17. Permissions, transactions and other
- **Permissions:** `GRANT`, `REVOKE`, `TO` / `FROM ROLE`.
- **Transactions:** `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`.
- **Types:** `CAST`, `TRY_CAST` (NULL on parse error), `::` (shorthand cast), `INT`, `VARCHAR`, `DATE`, `TIMESTAMP`, `BOOLEAN`, `VARIANT`.
- **Other:** `PIVOT` / `UNPIVOT`, `FLATTEN` (expand semi-structured arrays/objects), `SAMPLE` (sampling), `AT` / `BEFORE` (Time Travel), `EXPLAIN` (query plan), `DESCRIBE`, `SHOW`, `USE`, `INTERVAL`, `CURRENT_DATE`, `CURRENT_TIMESTAMP`, `TRUE` / `FALSE`.

## Practical SQL Habits (Extra Section)

- **Prefer `NOT EXISTS` over `NOT IN` on nullable columns:** One `NULL` in a subquery list can make `NOT IN` return zero rows unexpectedly.
- **Avoid `SELECT *` in production queries:** Hurts column pruning, breaks covering indexes, and leaks schema changes downstream.
- **Keep transactions short and deterministic:** Do not hold row locks across network calls or slow external APIs.

<div align="center">
  <img src="diagrams/sql_keyword_reference.svg" width="1200" />
</div>
