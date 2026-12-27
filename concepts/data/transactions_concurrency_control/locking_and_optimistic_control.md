# Locking and optimistic vs pessimistic control

Locks let a transaction claim data before touching it, so conflicting access is blocked directly. This page starts with the lock types, then contrasts that pessimistic approach with optimistic checks at save time, and ends with the explicit row locks (`SELECT ... FOR UPDATE`) and deadlocks that locking brings.

## Locking

Locking is a coordination mechanism where a transaction requests permission before reading or modifying data. By controlling who can touch which record at any given moment, locks prevent conflicting edits and keep concurrent transactions from corrupting shared state.

### Shared (`S`) vs. exclusive (`X`) locks

* **Shared (`S`) lock (read lock):** Allows multiple transactions to read the same resource at the same time, while blocking any write requests until all `S` locks are released.
* **Exclusive (`X`) lock (write lock):** Grants sole read and write authority on the target, blocking both `S` and `X` lock requests from other transactions.
* **Compatibility rule:** Multiple `S` locks coexist peacefully (`S + S` is allowed), whereas `X` is incompatible with everything (`S + X` and `X + X` must wait).
* **In simple words:** Many readers can view the record at once, while one writer needs solo control to edit.

### Row vs. table locks (lock granularity)

Lock granularity refers to how much data a single lock covers, trading memory overhead against concurrency.

* **Row locks:** Protect individual records → high concurrency and minimal contention on large tables, because different transactions can edit different rows at the same time. The trade off is higher memory and CPU overhead to track many individual locks.
* **Page locks:** An intermediate level used by some engines that locks a fixed storage page (for example, 8 KB or 16 KB) containing multiple rows.
* **Table locks:** Protect an entire table → very cheap to track and ideal for bulk DDL changes (like `ALTER TABLE`) or heavy batch imports, yet stalls all unrelated queries on that table.
* **Lock escalation:** When a single transaction acquires too many row locks, some database engines automatically promote those row locks into a coarser page or table lock to prevent memory exhaustion.

### Intention locks (`IS`, `IX`, `SIX`)

Intention locks are lightweight hierarchical markers placed on a parent resource (such as a table or page) to signal what kind of locks a transaction plans to hold or currently holds on descendants underneath.

* **`IS` (Intention Shared):** Signals an intent to acquire `S` locks on specific rows below.
* **`IX` (Intention Exclusive):** Signals an intent to acquire `X` locks on specific rows below.
* **`SIX` (Shared with Intention Exclusive):** Holds an `S` lock on the entire table (to read all rows) while intending to place `X` locks on a few specific rows below.
* **How it works:** Before acquiring a row level `X` lock, a transaction first takes `IX` on the table. If another transaction requests a table level `X` lock, it checks the table header once, immediately sees `IX`, and knows rows are busy without scanning millions of row locks.
* **Watch out:** Intention locks never block normal row level work on different rows (`IX` and `IX` are compatible); they exist solely to make coarse versus fine lock checks fast.


### Gap locks and next key locks

Row locks only protect rows that already exist. When a transaction runs a range query, another transaction can still insert a brand new row into that matching range, causing **phantom reads**. To block those inserts, lock based engines guard the empty spaces between index entries as well.

Suppose an index has existing keys `10`, `20`, and `50`. A normal row lock only locks those existing rows, so another transaction can still insert `25` or `30` in between.

* **Gap lock:** Locks the open space between two existing index values (or before the first or after the last index entry) without locking the rows themselves, stored as a lock marker on an index entry. For example, a gap lock on `(20, 50)` blocks `INSERT` of key `25` or `30`, while still letting another transaction edit existing row `50`.
* **Next key lock:** Combines a **record lock** on an index entry with a **gap lock** on the space right before it (for example, `(20, 50]`). Because the record lock sits on `50`, concurrent transactions cannot update or delete row `50`, and because the gap lock covers `(20, 50)`, they also cannot insert new keys into that open space before it.
* **How it works:** Stopping new inserts inside the scanned index range keeps repeated range queries inside the same transaction returning the same set of rows.
* **Where it is applied:** In MySQL InnoDB (mainly under `Repeatable Read`), locking reads or writes on a range, a non unique index, or a missing key (`WHERE id = 25 FOR UPDATE`) attach these locks to index entries or page boundaries.
* **Watch out:** Gap locks can add extra waits and deadlocks on insert heavy tables, especially around secondary indexes or `SELECT ... FOR UPDATE` lookups that match no existing rows, and PostgreSQL does not use classic InnoDB gap locks for normal reads.

<div align="center">
  <img src="diagrams/locking.svg" width="1200" />
</div>

<br>

---

## Optimistic vs pessimistic locking, version columns, compare and swap

These patterns decide when a system pays the cost of coordination: upfront before touching data (pessimistic) or at commit time when saving changes (optimistic).

### Pessimistic locking

* **How it works:** Assumes collisions are likely and grabs locks before reading or modifying data so nobody else can interfere mid flow.
* **Best fit:** High contention hot rows, strict inventory or ledger updates, or workflows where redoing wasted work is expensive.
* **Watch out:** Transactions wait in line behind one another, which lowers throughput, and holding locks across slow network calls or user pauses can stall unrelated queries.

### Optimistic locking

* **How it works:** Assumes collisions are rare, reads freely without taking locks, and verifies nothing changed before applying the update.
* **Best fit:** Read heavy systems, workflows spanning human review or multi step API calls without holding locks open, or stores where two transactions rarely edit the same row at once.
* **Watch out:** Under heavy contention on the same row, failed checks trigger frequent retries and waste CPU cycles.

### Version columns (optimistic concurrency control)

* **How it works:** Keeps an increasing `version` integer (or row `etag`) on the record and checks that it still matches the read value before incrementing `version → version + 1`.
* **Example flow:** Transaction `T1` reads order `4091` at `version = 7`, finishes validation, and runs the update below. If `T2` already updated the order to `version = 8`, zero rows match and `T1` detects the conflict.

```sql
UPDATE orders
SET status = 'PAID', version = version + 1
WHERE id = 4091 AND version = 7;
```

* **Watch out:** Protects a single row against lost updates, yet does not automatically enforce rules across multiple rows or tables without extra coordination.

### Compare and swap (`CAS`)

* **How it works:** Executes an atomic check and write in one indivisible step, replacing a value only when it still matches the expected state.
* **Database equivalent:** Conditional `UPDATE ... WHERE` predicates (such as `version = 7` or `balance >= 100`) act as row level `CAS`, and zero affected rows signal a conflict to retry or abort.
* **Watch out:** Guarantees atomicity on one target check and write, not multi table transactions, so retries still need a cap and idempotency.

<div align="center">
  <img src="diagrams/optimistic_vs_pessimistic_locking.svg" width="1200" />
</div>

<br>

---

## SELECT ... FOR UPDATE

`SELECT ... FOR UPDATE` places exclusive row locks on matching rows during a read so no other transaction can modify, lock for update, or delete those rows until the current transaction commits or rolls back. It turns a normal read into a pessimistic reservation step when application logic depends on the read values staying unchanged.

```sql
BEGIN;

SELECT id, available_qty
FROM inventory
WHERE sku = 'SKU-88'
FOR UPDATE;

UPDATE inventory
SET available_qty = available_qty - 1
WHERE sku = 'SKU-88' AND available_qty > 0;

COMMIT;
```

### How it works in practice

* **Read then mutate safely:** Transaction `T1` reads `available_qty = 5` for `SKU-88` and locks that row. Transaction `T2` attempting `SELECT ... FOR UPDATE`, `UPDATE`, or `DELETE` on `SKU-88` waits until `T1` finishes, preventing double allocation or lost updates.
* **Interaction with normal reads:** In MVCC engines such as PostgreSQL, plain non locking `SELECT` queries still read a snapshot without blocking. In MySQL InnoDB, locking behavior depends on isolation level and gap or next key rules when ranges or missing keys are involved.
* **Transaction lifetime:** Locks stay held until `COMMIT` or `ROLLBACK`, so external HTTP calls, retries, or user waits should never happen inside the transaction.

### Useful modifiers

* **`NOWAIT`:** Returns a lock error immediately instead of waiting in a queue when a target row is already locked. This is useful for user facing requests where failing fast is better than hanging the connection.
* **`SKIP LOCKED`:** Skips rows that are already locked and returns only unlocked rows, making it the standard pattern for database backed job queues and worker pools.
* **`FOR SHARE`:** Acquires a shared row lock that allows other readers to share the lock while blocking writers until the transaction ends.
* **`FOR NO KEY UPDATE`:** PostgreSQL specific narrower lock mode that blocks row updates without blocking foreign key checks on referenced rows, reducing unnecessary lock conflicts.

### Watch outs and interview traps

* **Index usage matters:** A `FOR UPDATE` query without a selective index can escalate lock coverage across many scanned rows or an entire table.
* **Consistent lock ordering:** Acquiring `FOR UPDATE` locks on multiple rows or tables in inconsistent orders creates deadlocks.
* **Check constraints still matter:** Pairing `FOR UPDATE` with a conditional `WHERE` guard (such as `available_qty > 0`) adds defense in depth against bugs or partial rollbacks.

<div align="center">
  <img src="diagrams/select_for_update.svg" width="1200" />
</div>

<br>

---

## Deadlocks

A deadlock happens when two or more transactions form a circular wait, where each transaction holds a lock that another one needs and none can move forward without outside intervention. For example, transaction `T1` locks account `10` and tries to lock account `20`, while transaction `T2` locks account `20` and tries to lock account `10`.

### Detection

* **Wait for graph:** The database tracks who is waiting on whom using a directed dependency graph.
* **Victim selection:** When a cycle appears, the engine aborts one transaction (often chosen by lowest cost, youngest age, or least undo work) and rolls it back so the others can proceed.
* **Trade off:** Cycle detection catches deadlocks quickly, yet scanning lock graphs adds CPU overhead under very high concurrency.

### Prevention

* **Lock ordering:** Acquire locks in a fixed, deterministic order across every service and query path (for example, always locking accounts in ascending `account_id` order). Removing circular requests stops cycles before they form.
* **Batching and coarser scopes:** Combining related steps or avoiding unnecessary lock hopping across separate statements reduces the number of overlapping lock points.
* **Wait die scheme:** An older transaction waits for a younger one, whereas a younger transaction trying to wait on an older one aborts and restarts.
* **Wound wait scheme:** An older transaction preempts (aborts) a younger one holding the lock, whereas a younger transaction waits for an older one.

### Timeouts

* **Bounded waits:** Settings such as `lock_timeout` or statement timeouts cap how long a query waits for a lock before failing with an error.
* **Watch out:** Timeouts are a safety net, not proof of a deadlock. A slow but valid writer can trigger a timeout even without a cycle, so callers should handle errors with bounded, idempotent retries.

<div align="center">
  <img src="diagrams/deadlocks.svg" width="1200" />
</div>

<br>
