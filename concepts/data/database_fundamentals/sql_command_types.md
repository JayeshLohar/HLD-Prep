# SQL command types

SQL statements are grouped into five operational families based on whether they shape schemas, retrieve rows, mutate data, manage privileges, or govern transaction boundaries.

## DDL (Data Definition Language)

Defines, modifies, or removes database objects (tables, indexes, views, schemas). Most DDL statements are **auto-committed** in relational engines and acquire heavy metadata locks.

* **`CREATE`:** Allocates a new object (table, index, view, constraint).

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    total_cents BIGINT NOT NULL CHECK (total_cents >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

* **`ALTER`:** Mutates an existing object's structure (add/drop columns, change types, add constraints). Can trigger table rewrites or lock contention depending on the engine and operation.

```sql
ALTER TABLE orders ADD COLUMN currency CHAR(3) NOT NULL DEFAULT 'INR';
```

* **`DROP`:** Permanently removes an object and its dependent definitions/indexes from the catalog.

```sql
DROP TABLE IF EXISTS staging_orders;
```

* **`TRUNCATE`:** Removes all rows from a table quickly by deallocating data pages/extents rather than logging individual row deletes. Often bypasses row-level triggers and cannot always be rolled back in every engine.

```sql
TRUNCATE TABLE staging_orders RESTART IDENTITY;
```

## DQL (Data Query Language)

Retrieves and shapes read sets without mutating table state (aside from side effects like temp tables, query hints, or read locks under certain isolation levels).

* **`SELECT`:** Projects columns, filters via `WHERE`/`HAVING`, joins relations, aggregates, computes window functions, and orders or paginates results.

```sql
SELECT customer_id, SUM(total_cents) AS spend_cents
FROM orders
WHERE created_at >= DATE '2026-01-01'
GROUP BY customer_id
HAVING SUM(total_cents) >= 100000
ORDER BY spend_cents DESC;
```



## DML (Data Manipulation Language)

Inserts, modifies, removes, or reconciles rows inside existing tables. Changes remain isolated or uncommitted until transaction boundaries finalize them.

* **`INSERT`:** Appends new tuples (single-row, multi-row bulk, or `INSERT ... SELECT`); supports conflict handling (`ON CONFLICT` / `ON DUPLICATE KEY`).

```sql
INSERT INTO orders (order_id, customer_id, total_cents)
VALUES (1001, 42, 249900)
ON CONFLICT (order_id) DO NOTHING;
```


* **`UPDATE`:** Modifies column values on rows matching `WHERE` (omitting `WHERE` touches the entire table).

```sql
UPDATE orders
SET total_cents = total_cents - 5000
WHERE order_id = 1001;
```


* **`DELETE`:** Removes rows matching `WHERE`, generating undo/WAL records per row and leaving dead tuples/tombstones for vacuuming or compaction.

```sql
DELETE FROM orders
WHERE order_id = 1001;
```


* **`MERGE`:** Performs conditional `INSERT`, `UPDATE`, and/or `DELETE` against a target table from a source dataset in a single statement (upsert/CDC reconciliation).

```sql
MERGE INTO orders AS target
USING order_updates AS src
ON target.order_id = src.order_id
WHEN MATCHED THEN UPDATE SET total_cents = src.total_cents
WHEN NOT MATCHED THEN INSERT (order_id, customer_id, total_cents)
    VALUES (src.order_id, src.customer_id, src.total_cents);
```


## DCL (Data Control Language)

Controls object-level and system-level permissions for roles or users.

* **`GRANT`:** Assigns privileges (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `EXECUTE`, schema usage) to a role or user, optionally with grant delegation.

```sql
GRANT SELECT, INSERT ON orders TO analytics_writer;
```


* **`REVOKE`:** Withdraws previously granted privileges (use `CASCADE` when revoking grant chains if required by the engine).

```sql
REVOKE INSERT ON orders FROM analytics_writer;
```



## TCL (Transaction Control Language)

Governs atomicity, consistency, and durability boundaries around DML work.

* **`BEGIN`:** Starts an explicit transaction block (syntax varies slightly across dialects: `BEGIN`, `START TRANSACTION`).

```sql
BEGIN;
```


* **`COMMIT`:** Permanently persists all changes made in the current transaction and releases held locks.

```sql
COMMIT;
```


* **`ROLLBACK`:** Discards uncommitted changes in the current transaction (or reverts back to a named savepoint).

```sql
ROLLBACK;
```


* **`SAVEPOINT`:** Establishes an intra-transaction checkpoint so partial failures can undo back to `SAVEPOINT` without aborting the entire transaction.

```sql
SAVEPOINT before_adjustment;
UPDATE orders SET total_cents = 0 WHERE order_id = 1001;
ROLLBACK TO SAVEPOINT before_adjustment;
```

<div align="center">
  <img src="diagrams/sql_command_types.svg" width="1200" />
</div>