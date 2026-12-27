# ACID and BASE

Transactional guarantees define how a database behaves under concurrent reads/writes, partial failures, crashes, and network partitions. In system design and interviews, the core contrast is **strict transactional correctness** (ACID) versus **availability and partition tolerance with eventual convergence** (BASE), with **savepoints** acting as fine-grained rollback checkpoints inside a transaction.

## ACID

ACID is the set of four guarantees that keep database transactions reliable when things fail or happen at the same time.

* **Atomicity:** Everything in a transaction happens together, or none of it does → if one step fails, every earlier change in that transaction gets undone.
  * **How it works:** The database uses undo logs, shadow copies, or MVCC versions so half-finished changes stay hidden until commit.
  * **Watch out:** Doing this across multiple servers (like 2PC) adds latency and makes coordinator failures hurt more.
* **Consistency:** Every committed transaction moves the database from one valid state to another → all DB rules (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, unique indexes, triggers) stay intact.
  * **How it works:** The engine checks constraints on each write or at commit time, while application logic handles business rules the schema cannot express.
  * **Watch out:** This is not a standalone concurrency algorithm; it is a shared contract between DB rules and transactions.
* **Isolation:** Transactions running at the same time do not step on each other → the end result looks like they ran one after another (or within a clearly defined weaker level).
  * **How it works:** Locking (`2PL`), multiple row versions (`MVCC`), or conflict detection (`SSI`).
  * **Watch out:** Looser isolation gives higher throughput, but opens the door to anomalies (dirty/non-repeatable/phantom reads, lost updates, write skew).
* **Durability:** Once a transaction commits, the data stays saved even after a crash, restart, or power loss.
  * **How it works:** Changes are written to a Write-Ahead Log (`WAL`) and flushed to disk (`fsync`) before the database confirms the commit, backed by checkpoints and replicas.
  * **Watch out:** Async replication can still lose committed writes if the primary dies before syncing → use synchronous quorum writes when that risk is unacceptable.

<br>

---

## BASE

BASE is a consistency model built to keep distributed systems available during outages. It is common in distributed key-value stores, wide-column DBs, and multi-region caches or queues where network issues force a trade-off against strict, immediate consistency.

* **Basically Available:** The system keeps answering reads and writes even when some nodes or network links fail → responses may be stale, degraded, or partial instead of failing completely.
  * **How it works:** Fallback replicas, sloppy quorums, and local queues absorb traffic while unhealthy nodes recover.
  * **Watch out:** Prioritizing availability without clear limits can expose stale stock counts, duplicate actions, or conflicting writes.
* **Soft state:** Stored data can change over time even without new client writes → driven by background sync, gossip, TTL expiry, or async replication.
  * **How it works:** Nodes share summaries of stored data, remove expired entries, and catch up on delayed updates in the background.
  * **Watch out:** Debugging becomes harder because two reads at different times can return different values even when no new writes arrive.
* **Eventually consistent:** Once new writes stop, all replicas converge to the same state over time.
  * **How it works:** Systems combine quorum overlap (`R + W > N`), read repair, hinted handoff, Merkle-tree anti-entropy, and conflict resolution (`LWW`, vector clocks, `CRDTs`).
  * **Watch out:** "Eventual" sets no fixed time limit on convergence, quorum overlap breaks under sloppy quorums during partitions, and `LWW` can silently drop updates when clocks drift → pair with idempotent retries and clear conflict rules.

### Quorum parameters (`R`, `W`, `N`)

* **`N` (Replication factor):** Total number of replicas storing a copy of the data.
* **`W` (Write quorum):** Number of replicas that must confirm a write before it counts as successful.
* **`R` (Read quorum):** Number of replicas queried during a read.

### Why `R + W > N` matters

* **Guaranteed overlap:** When `R + W > N`, the read set and write set share at least one replica → a read has a chance to observe the newest write if version numbers or timestamps are compared.
* **Common setups for `N = 3`:**
  * `W = 2, R = 2` → balanced overlap that tolerates 1 node down for both reads and writes.
  * `W = 3, R = 1` → favors fast reads and strict write durability, but any single node outage blocks writes.
  * `W = 1, R = 3` → favors fast writes, but reads become slower and need all 3 replicas reachable.
  * `W = 1, R = 1` → maximum speed and availability, with no overlap guarantee against stale reads.

### ACID vs. BASE at a glance

| Dimension | ACID | BASE |
| :--- | :--- | :--- |
| **Primary bias** | Correctness and strict DB rules | Availability and partition resilience |
| **Consistency timing** | Immediate → valid on every commit | Eventual → replicas converge over time |
| **Concurrency / state** | Locking (`2PL`), `MVCC`, or `SSI` | Async replication, quorums, and soft state |
| **Failure behavior** | Roll back or reject writes to stay valid | Serve stale/partial responses and reconcile later |
| **Typical fit** | Ledgers, payments, inventory reservations | Feeds, telemetry, shopping carts, caches |

<br>

---

## Savepoints

A **savepoint** is a named checkpoint inside an active transaction that lets you roll back a sub-sequence of statements without aborting the entire transaction:

* **Lifecycle:** `SAVEPOINT sp_name` → execute statements → `ROLLBACK TO SAVEPOINT sp_name` (undoes work after `sp_name`, keeps earlier work and locks/snapshot) or `RELEASE SAVEPOINT sp_name` (discards the marker).
* **Use cases:** Retrying a conflicting row operation in a batch, handling recoverable constraint errors inside a multi-step workflow, or isolating partial failures before `COMMIT`.
* **Operational caveats:**
  * Does **not** commit anything; final durability still requires `COMMIT`.
  * Can retain row locks, WAL/undo bloat, and subtransaction IDs (in MVCC engines like PostgreSQL, heavy nested savepoints can stress subtransaction tracking).
  * Not every engine or DDL statement supports fine-grained rollback.

```sql
BEGIN;

INSERT INTO orders (order_id, customer_id, total_cents)
VALUES (2001, 42, 150000);

SAVEPOINT after_order_insert;

-- Suppose this adjustment fails validation or triggers a conflict
UPDATE orders SET total_cents = -10 WHERE order_id = 2001;
ROLLBACK TO SAVEPOINT after_order_insert;

INSERT INTO order_audit (order_id, status)
VALUES (2001, 'CREATED_WITHOUT_ADJUSTMENT');

COMMIT;
```

<div align="center">
  <img src="diagrams/acid_and_base.svg" width="1200" />
</div>