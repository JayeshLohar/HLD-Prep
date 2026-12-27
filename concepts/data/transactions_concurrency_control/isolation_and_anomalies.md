# Isolation levels and anomalies

Isolation controls how visible one transaction's changes are to other transactions running at the same time. Stronger isolation prevents more race conditions, while weaker isolation lets more queries run concurrently.

## Isolation levels

Isolation controls how visible one transaction's changes are to other transactions running at the same time. Stronger isolation prevents more race conditions, while weaker isolation lets more queries run concurrently.

* **Read Uncommitted:** A transaction can read rows that other transactions have written but not committed yet → highest concurrency, weakest safety, almost never safe for real business logic.
  * **How it works:** Readers skip lock and snapshot checks and read in-place or unverified writes directly.
  * **Watch out:** If the writer rolls back, the transaction just acted on data that never officially existed.

* **Read Committed:** Every statement inside a transaction sees only data that was already committed before that statement started → blocks dirty reads, making it the default in many databases.
  * **How it works:** Each statement takes a fresh snapshot or acquires short-lived read locks that release quickly.
  * **Watch out:** Re-reading the same row or range inside one transaction can return different committed values (**non-repeatable reads** and **phantoms**) if another transaction commits in between.

* **Repeatable Read:** A transaction keeps a consistent view of rows it reads across the whole transaction → blocks dirty reads and non-repeatable reads, though exact behavior depends on the database engine.
  * **How it works:** Locking engines (`2PL`) hold read locks longer (which can still allow phantom rows), while `MVCC` engines diverge → PostgreSQL uses a transaction-level snapshot that also avoids phantoms in normal reads, and MySQL InnoDB combines snapshots with next-key locks.
  * **Watch out:** "Repeatable Read" does not mean the same thing across every DB engine, and it still does not stop every multi-row conflict.

* **Snapshot Isolation (SI):** A transaction reads from a frozen, point-in-time committed snapshot taken when it starts (or on its first read) → readers never block writers and writers never block readers.
  * **How it works:** First-committer-wins blocks two transactions from overwriting the exact same key at once.
  * **Watch out:** Two transactions can read overlapping state, write to different rows, and both commit even though the combined result breaks a DB rule (**write skew**).

* **Serializable:** The final state matches some sequential, one-after-another execution of all committed transactions → strongest safety, highest chance of retries or lock waits.
  * **How it works:** Strict `2PL` with range/predicate locks, **Serializable Snapshot Isolation (SSI)** (tracking read-write dependency cycles and aborting one transaction), or deterministic ordering.
  * **Watch out:** Higher contention can trigger deadlocks or serialization aborts (`SQLSTATE 40001`), so application code needs bounded, idempotent retries.

### Quick memory hooks

* **Read Uncommitted** → Peeking at **unsaved changes** that might still change or disappear.
* **Read Committed** → Each query only sees **finished saves** up to that point.
* **Repeatable Read** → Rows already read stay **the same** during the trip.
* **Snapshot Isolation** → One **frozen photo** for reads; only **same-row edits** clash.
* **Serializable** → Looks like **one line of work** ran one at a time.

### Quick engine notes

* **PostgreSQL:** Maps `Repeatable Read` to Snapshot Isolation (no dirty/non-repeatable/phantom reads in standard queries, but write skew is still possible) and implements `Serializable` via `SSI`.
* **MySQL (InnoDB):** Uses `Repeatable Read` as default with MVCC snapshots plus gap/next-key locking to suppress most phantoms.
* **SQL Server:** Supports `2PL` levels plus `READ COMMITTED SNAPSHOT` and `SNAPSHOT` isolation.

<div align="center">
  <img src="diagrams/isolation_levels.svg" width="1200" />
</div>

<br>

---

## Anomalies

Concurrency anomalies are unexpected data states that appear when multiple transactions run at the same time without strict enough isolation.

* **Dirty read:** Transaction `T1` reads uncommitted rows written by `T2` → if `T2` rolls back, `T1` made decisions on data that never officially existed.
  * **How it works:** Readers inspect in-place or unverified writes before commit.
  * **Watch out:** Easy to confuse with a phantom read, though this is about uncommitted rows rather than range changes.

* **Dirty write:** `T1` overwrites an uncommitted value written by `T2` → breaks rollback order and atomicity because neither transaction knows which undo state is valid.
  * **How it works:** Two transactions mutate the same uncommitted row concurrently without write locks.
  * **Watch out:** Almost all databases block this with write locks even at weak isolation levels.

* **Non-repeatable read:** Within one transaction, reading the same row twice returns different committed values → `T2` updated and committed that row in between.
  * **How it works:** Under `Read Committed`, each statement sees a fresh snapshot or drops read locks early.
  * **Watch out:** Targets an existing row changing in place, unlike a phantom read.

* **Phantom read:** Re-running a filter or range query returns newly inserted or deleted rows → `T2` added or removed matching rows while `T1` was running.
  * **How it works:** Row-level locks on existing rows do not block inserts into an open index range.
  * **Watch out:** Behavior varies across engines depending on snapshots, gap locks, or predicate locks.

* **Lost update:** `T1` and `T2` both read a value, compute updates independently, and write back → the later commit silently overwrites the earlier update (`read → modify → write` race).
  * **How it works:** Neither transaction checks whether the row changed between read and write.
  * **Watch out:** Can still happen under `Read Committed` if updates are done in application code.

* **Write skew:** Two transactions read the same overlapping rows, update different rows, and both commit → the final combined state breaks a business rule (for example, two on-call doctors both see the other is covering, both mark themselves off duty, and zero doctors remain on call).
  * **In simple words:** Neither transaction touches the exact same row, so both saves succeed even though the overall rule is broken.
  * **How it works:** First-committer-wins checks only whether two transactions modified the same row key, so disjoint writes do not trigger a write-write conflict.
  * **Watch out:** A classic trap under Snapshot Isolation and MVCC `Repeatable Read` (such as PostgreSQL) → fix with `Serializable`, explicit row locking (`SELECT ... FOR UPDATE`), or database constraints.
* **Read skew:** Transaction `T1` reads account `A` before a transfer, then reads account `B` after `T2` commits a transfer from `A` to `B` → `T1` sees an inconsistent cross-row state that never existed at one single moment (for example, missing money before the credit shows up).
  * **In simple words:** Reading two related rows at two different moments while a transfer moves between them.
  * **How it works:** Statement-level visibility lets later statements inside `T1` observe newer commits than earlier statements in the same transaction.
  * **Watch out:** Fixed by transaction-level snapshots (such as Snapshot Isolation or `Repeatable Read` in MVCC engines) or `Serializable` execution.

### Quick anomaly memory hooks

* **Dirty read** → Reading **unsaved rows** that might still change or roll back.
* **Dirty write** → Overwriting **unsaved edits** from someone else, breaking undo order.
* **Non-repeatable read** → Same row **changes in place** between two reads in one transaction.
* **Phantom read** → Filter or range query **gains or loses rows** mid-transaction.
* **Lost update** → Two edits **overwrite each other** because neither checked for a newer save.
* **Write skew** → Different rows get edited, **breaking a combined rule** even with no key clash.
* **Read skew** → Related rows read at **different moments** show an **out-of-sync total**.

### Isolation vs. anomaly matrix

| Isolation model | Dirty write | Dirty read | Read skew | Non-repeatable read | Lost update | Phantom read | Write skew |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Prevented (usually) | Possible | Possible | Possible | Possible | Possible | Possible |
| **Read Committed** | Prevented | Prevented | Possible | Possible | Engine-dependent | Possible | Possible |
| **Repeatable Read (`2PL`)** | Prevented | Prevented | Prevented | Prevented | Prevented | Possible | Prevented (via locks) |
| **Snapshot Isolation (`MVCC`)** | Prevented | Prevented | Prevented | Prevented | Prevented (FCW) | Prevented (snapshot) | Possible |
| **Serializable (`SSI` / `2PL`)** | Prevented | Prevented | Prevented | Prevented | Prevented | Prevented | Prevented |

### Practical mitigation patterns

* **Atomic conditional writes:** Push the guard and math into a single SQL statement (`UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100`) → avoids application-side `read → check → write` races.
* **Explicit locking:** Use `SELECT ... FOR UPDATE` (or `FOR NO KEY UPDATE` / `SKIP LOCKED` for worker queues) when contending on hot rows → serializes access to the exact rows being mutated.
* **Conflict retries:** Wrap `SSI` or Snapshot Isolation serialization failures (`SQLSTATE 40001`) in bounded, idempotent retry loops → keeps requests resilient under contention without sacrificing correctness.

<div align="center">
  <img src="diagrams/anomalies.svg" width="1200" />
</div>

<br>

---

## Schedule recoverability and lock escalation

Schedule recoverability and lock mechanics govern whether rollbacks stay safe and how concurrency scales under heavy lock volume.

* **Cascading aborts:** One transaction fails and rolls back, forcing other transactions that read its uncommitted writes to roll back as well.
  * **How the chain starts:** `T1` updates row `A` and releases its lock before committing, `T2` reads that uncommitted value from `A` and updates row `B`, and `T3` reads row `B`.
  * **What triggers the cascade:** `T1` hits an error or aborts, so `T2` cannot stay valid and must abort too, which in turn forces `T3` to abort.
  * **Why it matters:** A single failure can ripple across active transactions, wasting work and complicating recovery.
  * **How to prevent it:** Strict `2PL` and rigorous `2PL` hold write locks until commit or abort, so no other transaction can read uncommitted changes in the first place.

* **Recoverable schedules:** A transaction `T2` that reads data written by `T1` cannot commit until `T1` commits first.
  * **Why it matters:** If `T1` aborts after `T2` already committed, the database cannot undo `T2`'s external effects cleanly.
  * **How `2PL` relates:** Basic `2PL` does not guarantee this on its own, while strict `2PL` and rigorous `2PL` enforce it automatically.

* **Avoids cascading aborts (ACA):** Transactions only read values written by already committed transactions.
  * **Why it matters:** Eliminates domino rollbacks while still allowing flexibility compared to strict lock retention if a concurrency control scheme permits early lock release after commit.
  * **Relationship to recoverability:** Every ACA schedule is recoverable, though not every recoverable schedule avoids cascading aborts.

* **Strict schedules:** No transaction can read or overwrite a value written by `T1` until `T1` either commits or aborts.
  * **Why it matters:** Makes rollback logic straightforward because before images stay untouched by other transactions during recovery.
  * **Relationship to `2PL`:** Strict `2PL` is the locking protocol designed to produce strict schedules.

* **Lock escalation and lock upgrades:** Two mechanisms a database uses to adjust lock strength or granularity as transaction needs and memory pressure grow.
  * **Lock upgrade:** A transaction promotes a shared (`S`) read lock to an exclusive (`X`) write lock on the same row when it later decides to modify that data. If two transactions hold `S` locks on the same row and both request an upgrade, they wait on each other and form a deadlock.
  * **Lock escalation:** When a transaction holds too many small row or page locks, the database combines them into a single table lock so lock tracking does not use up too much memory.
  * **Trade-off:** Lock upgrades avoid releasing and re acquiring locks on the same row at the risk of deadlocks, while lock escalation saves memory at the cost of blocking unrelated transactions on the same table.

* **Wait-die and wound-wait:** Timestamp based deadlock prevention schemes that avoid maintaining a runtime wait for graph.
  * **Wait-die (non preemptive):** Older transactions wait for younger ones, while younger transactions abort and retry when requesting a lock held by an older one.
  * **Wound-wait (preemptive):** Older transactions abort younger lock holders to take the resource, while younger transactions wait for older ones.
  * **Why it matters:** Both schemes use timestamps to prevent circular wait cycles without waiting for cycle detection.

### Quick schedule memory hooks

* **Recoverable** → Commits wait for **upstream commits**.
* **ACA** → Reads wait for **upstream commits**.
* **Strict** → Reads and writes wait for **upstream finish** (commit or abort).
* **Lock escalation** → Many tiny locks **merge into one big lock** to save memory.
* **Wait-die / wound-wait** → Timestamps break ties **before a cycle forms**.

<div align="center">
  <img src="diagrams/recoverability_lock_escalation.svg" width="1200" />
</div>