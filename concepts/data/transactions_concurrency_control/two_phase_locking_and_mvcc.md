# Two-phase locking and MVCC

Once locks and optimistic checks are clear, these are the two main ways an engine turns them into isolation: two-phase locking (2PL) controls when locks are acquired and released, while multi-versioning (MVCC) keeps historical copies so readers and writers step around each other.

## Two phase locking (2PL), strict 2PL

Two phase locking is a pessimistic scheduling protocol that enforces **conflict serializability** by splitting a transaction's lock lifetime into two phases. The core rule is simple: once a transaction starts giving back locks, it cannot ask for new ones.

### Classic `2PL` (Basic `2PL`)

* **Growing phase:** A transaction can acquire locks (`S` or `X`) as needed, and it cannot release any lock yet.
* **Shrinking phase:** As soon as the transaction releases even one lock, it enters the shrinking phase and can no longer acquire new locks.
* **Why the two phase rule works:**
  * **Lock point definition:** Every transaction has a **lock point**, which is the exact moment it holds all the locks it needs before releasing its first one.
    * **Order on row `A`:** Suppose `T1` and `T2` both touch row `A` and another row `B`. If `T1` acquires a lock on row `A` before `T2` does, `T1` is ahead on `A`.
    * **No new locks after release:** Once `T1` starts releasing locks, it enters the shrinking phase and cannot acquire any new locks.
    * **Constraint on row `B`:** Because `T1` cannot acquire new locks after releasing `A`, `T1` must already hold any needed lock on row `B` before releasing `A`. If `T2` holds the lock on row `B` at that moment, `T1` cannot wait for `T2` to release `B` and then acquire it later.
  * **Acyclic schedule:** A conflict map tracks who went first on each row, and the schedule is safe when there are no loops in it.
    * **Example setup:** `T1` wants `A` then `B`, while `T2` wants `B` then `A`. `T1` grabs `A` first (`T1` before `T2`), and `T2` grabs `B` first (`T2` before `T1`), which creates a two way loop.
    * **Why shrinking stops the loop:** Once `T1` starts releasing locks and enters the shrinking phase, it cannot grab new locks to flip the order on another row.
    * **Serial order exists:** With no loops in the map, transactions can line up in one clean serial order.
    * **Deadlock note:** If `T1` holds `A` while waiting on `B` and `T2` holds `B` while waiting on `A`, both stay stuck in a deadlock, so lock ordering, timeouts, or cycle detection still break the tie.
    
* **Example flow:** Imagine transactions `T1` and `T2` both need row `A` and row `B`. `T1` starts by taking an `X` lock on row `A`, then takes an `S` lock on row `B`, reaching its lock point with both locks held. Next, `T1` releases the `X` lock on row `A`, entering the shrinking phase. Now `T2` can grab the `X` lock on row `A` and proceed, while `T1` can only release its remaining `S` lock on row `B` and finish. If `T1` tried to take a new `X` lock on row `C` right after releasing row `A`, the engine would reject that request because `T1` is already shrinking.
* **Watch out:** Classic `2PL` guarantees conflict serializability, yet releasing `X` locks before commit still permits **dirty reads** and **cascading aborts**. If `T1` releases `X` on row `A`, transaction `T2` can read `A` and commit, and then if `T1` aborts, `T2` has already committed work based on uncommitted data.

### Strict `2PL`

* **Lock retention rule:** Holds all `X` locks until the transaction commits or aborts, while still allowing `S` locks to release earlier during the shrinking phase.
* **Isolation impact:** Because no other transaction can read or overwrite `T1`'s modified rows until `T1` finishes, downstream transactions never depend on uncommitted writes.
* **Guarantees:** Prevents cascading aborts and ensures recoverable schedules along with conflict serializability, because no transaction can read or overwrite uncommitted writes from `T1`.
* **Trade-off:** Keeps write locks until commit or abort, which increases lock contention on modified rows compared to basic `2PL`, though releasing read locks earlier still allows more read concurrency than rigorous `2PL`.

### Rigorous `2PL` (Strong Strict `2PL`)

* **Lock retention rule:** Holds **both** `S` and `X` locks until the transaction commits or aborts.
* **Isolation impact:** No other transaction can even acquire an `X` lock on data `T1` read until `T1` ends, so the commit order directly matches the serialization order.
* **Guarantees:** Provides the same serializability, recoverability, and cascading abort protection as strict `2PL`, while also making commit order match serialization order directly.
* **Trade-off:** Holds both read and write locks until commit or abort, so readers block writers longer and overall concurrency is lower than in strict `2PL`.

* **Comparison in practice:**

| Protocol | `X` lock release time | `S` lock release time | Cascading aborts | Recoverable schedule |
| :--- | :--- | :--- | :--- | :--- |
| Classic `2PL` | During shrinking phase | During shrinking phase | Possible | Not guaranteed |
| Strict `2PL` | At commit or abort | During shrinking phase | Prevented | Guaranteed |
| Rigorous `2PL` | At commit or abort | At commit or abort | Prevented | Guaranteed |

* **Watch out:** Longer lock retention increases queue wait times, tail latency, and deadlock probability under heavy traffic on the same rows. Also note that `2PL` does not prevent deadlocks on its own; production systems pair it with lock ordering, timeouts, or cycle detection.

<div align="center">
  <img src="diagrams/two_phase_locking.svg" width="1200" />
</div>

<br>

---

## Snapshot isolation and SSI

Snapshot Isolation (SI) and Serializable Snapshot Isolation (SSI) define how transactions read snapshots and detect conflicts without relying on heavy read locks. Together, they bridge the gap between high-throughput versioning and full serializability.

### Snapshot Isolation (SI)

* **Core idea:** A transaction reads from a frozen, point in time snapshot taken at start or first read, so readers do not block writers and writers do not block readers.
* **Visibility rule:** Every read inside the transaction sees only data committed before that snapshot boundary, ignoring changes made by concurrent or later transactions.
* **Conflict rule (first committer wins):** Concurrent transactions cannot both commit updates to the exact same row key, so the later writer to commit aborts.
* **Relationship to MVCC:** MVCC supplies the versioned row storage that makes snapshots possible, while SI defines the specific visibility and conflict rules enforced on top of those versions.
* **Concrete example:** Two doctors are on call, and policy requires at least one to stay available. Both transactions read the same snapshot showing two doctors on duty, then `T1` marks Doctor A off duty and `T2` marks Doctor B off duty. Because their writes hit different rows, SI allows both commits and leaves zero doctors on call (**write skew**).
* **Main blind spot:** Checking conflicts only per row key lets disjoint writes commit together and break cross row rules unless guarded by `Serializable` isolation, constraints, or explicit row locks (`SELECT ... FOR UPDATE`).

### Serializable Snapshot Isolation (SSI)

* **Core idea:** An optimistic concurrency control method that runs transactions on MVCC snapshots while tracking read write dependency edges in the background.
* **How it catches conflicts:** Instead of blocking reads with locks, the engine records when `T1` reads data that `T2` later modifies (or vice versa) and looks for dangerous cycles of consecutive read write edges.
* **Concrete example:** In the same on call scenario, `T1` reads Doctor B's status and modifies Doctor A, while `T2` reads Doctor A's status and modifies Doctor B. SSI detects the mutual read write dependency cycle and aborts one transaction, forcing a retry against the updated state.
* **Why it matters:** Catches write skew and phantom anomalies that plain SI misses, aborting one conflicting transaction so committed results match a valid sequential order.

<div align="center">
  <img src="diagrams/snapshot_isolation.svg" width="1200" />
</div>

<br>

---

## MVCC (multi-version concurrency control)

MVCC keeps multiple versions of a row tagged with transaction visibility metadata so readers can inspect a consistent past version without waiting on active writers. Instead of blocking readers behind write locks, each query reads the exact version that matches its snapshot.

### Core idea (readers and writers)

* In a pure locking protocol (`2PL`), a writer holding an exclusive (`X`) lock blocks readers from touching that row until commit or abort.
* In MVCC, an update leaves the older committed version intact while creating a newer version for the writer, so concurrent readers keep reading the older version without waiting.

### How versioning works under the hood

* Each row version stores transaction metadata, such as the transaction ID that created it and the transaction ID that deleted or replaced it.
* Updating a row creates a new version rather than overwriting the only copy in place.
* Append-only or out-of-place layouts (PostgreSQL style) store both old and new versions in the table heap, while background cleanup reclaims dead versions later.
* In-place with undo log layouts (MySQL InnoDB style) keep the latest version in the table and link older versions backward in an undo chain that readers walk when needed.
* Snapshot visibility rules compare each version's metadata against the transaction's snapshot boundary.
* `Read Committed` takes a fresh snapshot per statement, while `Repeatable Read` (snapshot mode) and `Snapshot Isolation` keep one snapshot for the full transaction.

### Concrete example (`T1` reading while `T2` updates)

* Row `A` starts with balance `100`, committed earlier by transaction `T0`.
* `T1` starts a read transaction and receives a snapshot that sees commits up to `T0`.
* `T2` updates row `A` to `200`, creating a new version owned by `T2`, and commits.
* `T1` reads row `A` again, sees that `T2` committed after `T1`'s snapshot boundary, and still reads `100`.

### Watch out (write-write conflicts still exist)

* **Scope of MVCC:** MVCC avoids read-write blocking, not write-write conflicts.
* **Same-row updates:** Two transactions updating the exact same row still rely on row-level write locks, first-committer-wins checks, or serialization checks so one commit does not silently overwrite the other.
* **Write skew under Snapshot Isolation:** Because Snapshot Isolation checks conflicts per row key rather than across a shared rule, two transactions can read overlapping rows, update different rows, and both commit even when the combined result breaks an invariant.
* **How to guard it:** Use `Serializable` isolation, database constraints, or explicit row locks (`SELECT ... FOR UPDATE`) when cross-row rules must hold.

### Long-running or idle transactions and bloat

* **Snapshot horizon stays stuck:** An open or idle transaction pins its old visibility boundary, forcing the database to keep older row versions alive.
* **Bloat and scan overhead:** Unreclaimed versions inflate tables, secondary indexes, and buffer pool usage, driving extra page reads, lower cache hit rates, and slower cleanup catch-up.

### Garbage collection

* Old row versions must stay available while any active transaction with an older snapshot still needs them.
* Background cleanup processes (such as PostgreSQL `VACUUM` or MySQL InnoDB purge threads) reclaim obsolete versions once safe.

<div align="center">
  <img src="diagrams/sample" width="1200" />
</div>

<br>
