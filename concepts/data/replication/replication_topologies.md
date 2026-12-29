# Replication topologies

<!--
Covers:
- Why replicate: availability, read scaling, latency, durability, maintenance and zero-downtime upgrades, what replication does not fix
- Single-leader (master–slave / primary–replica)
- Multi-leader (master–master)
- Leaderless (Dynamo-style)
- Topology comparison
- Synchronous vs asynchronous vs semi-synchronous replication
- Replication methods: statement-based, WAL shipping (physical), logical (row-based), position tracking and lag controls
-->

Replication copies data across multiple nodes so a system can keep serving traffic when machines fail, absorb higher read or write demand, and move data closer to users. The topology and sync mode you pick shape your consistency guarantees, failover complexity, and write latency.

## Why replicate

Replication keeps copies of your data across multiple machines so your system stays up during failures, scales out reads, lowers latency, and protects against data loss. In interviews, tie each reason to a concrete metric such as RTO, RPO, p99 read latency, or write headroom. Also call out what replication cannot solve on its own.

* **Availability and RTO:** 
  * If the primary node crashes or loses power, replicas can keep serving reads right away. A healthy replica can then take over writes after a short failover, which lowers your Recovery Time Objective (RTO) compared to restoring from cold backups.
* **Read scaling and workload isolation:** 
  * Heavy reads like search, analytics, exports, and reporting can fan out across replicas. That keeps them from starving the write path. You can also maintain different indexes or warmer caches on replicas so slow reports do not spike p99 latency for checkout or auth.
* **Latency and data locality:** 
  * Putting replicas closer to users in regional data centers cuts network round-trip times. That helps most for read-heavy features like feeds, catalogs, and profiles. You still have to watch cross-region lag if users expect fresh writes immediately after a save.
* **Durability and RPO:** 
  * Spreading copies across racks, Availability Zones, or regions reduces permanent loss when a drive fails or a zone goes dark. It tightens your Recovery Point Objective (RPO) compared to periodic snapshots, especially with semi-synchronous or synchronous replication.
* **Maintenance and zero-downtime upgrades:** 
  * Replicas give you a safe place to drain traffic, test query plans, rebuild indexes, or roll out engine versions. Logical replication also supports schema migrations and CDC streams into warehouses without locking the primary table.
* **What replication does not fix:** 
  * Replication is not a backup. Accidental `DROP TABLE` statements, bad `UPDATE` migrations, and logic bugs replicate to healthy followers too. You still need point-in-time recovery, snapshots, and delayed replicas.

<div align="center">
  <img src="diagrams/why_replicate.svg" width="1200" />
</div>

<br>

---

## Single-leader (primary–replica)

One node acts as the leader (primary) and owns all writes. It appends every mutation to its log (WAL, binlog, or oplog) and streams those changes to followers (replicas), which apply them in order and serve read queries.

* **How it works:** Clients send writes to the leader, and the leader ships either physical byte-level changes or logical row changes. Followers always trail the leader by at least network transit and replay time because changes happen on the leader first. That gap widens when bandwidth is tight or replay falls behind.
* **Best for:** Most Online Transaction Processing (OLTP) applications (PostgreSQL, MySQL, SQL Server, MongoDB replica sets), read-heavy workloads, and systems that need transactions, constraints, and a single source of truth.

### Pros

* **Simple correctness model:** One writer gives one total order of writes, so there are no write-write conflicts at the replication layer.
* **Easy to keep invariants:** Transactions, uniqueness, foreign keys, and auto-increment IDs work naturally because one node decides the order.
* **Read scaling:** Add followers to serve reads, and give them specialized indexes or warmer caches for reporting and analytics.
* **Mature tooling:** Backups, point-in-time recovery, and failover managers are well understood, and backups can run from a follower without loading the leader.
* **Tunable durability:** You can choose asynchronous, semi-synchronous, or synchronous replication per workload without changing the application.

### Cons

* **Write ceiling:** All writes go through one machine, so write throughput is limited by that node unless you scale up or shard.
* **Single point of failure until failover:** Writes stop while a new leader is detected and promoted, and the promotion itself carries risk (false detection, split brain, lost unreplicated writes).
* **Stale follower reads:** Lagging followers return old data, which causes read-your-writes and monotonic-read problems.
* **Cross-region write latency:** Users far from the leader's region pay the full round trip on every write.
* **Leader load:** The leader handles every write and also ships the log to every follower, so adding followers adds work to the leader.

### Watch-outs

* **False failovers:** A slow Garbage Collection (GC) pause or a network stall can look like a dead leader, and promoting a new one by mistake creates two leaders at once.
* **Read routing discipline:** Treat follower reads as possibly stale unless you route them deliberately using leader pinning, session stickiness, or Log Sequence Number (LSN) watermarks.
<div align="center">
  <img src="diagrams/single_leader_replication.svg" width="1200" />
</div>

<br>

---

## Multi-leader (master–master)

Multiple nodes accept writes independently and exchange changes asynchronously or in batches. You usually see this in active-active multi-region setups, offline-first apps, or phased database migrations.

* **How it works:** Each leader writes locally for low latency, then ships those changes to peer leaders. Leaders attach metadata such as node IDs, vector clocks, or version vectors to deduplicate events and avoid applying the same edit twice.
* **Best for:** Active-active multi-region deployments, offline-first clients and collaborative editing (where each device acts as a leader), and phased migrations between two live databases.

### Pros

* **Low write latency:** Writes are accepted at the nearest leader, so users do not pay a cross-region round trip.
* **Regional fault tolerance:** A regional outage does not block writes everywhere else. Each remaining region keeps working on its own.
* **Tolerates inter-region partitions:** Because replication between leaders is asynchronous, a link failure does not stop local writes.
* **Higher aggregate write capacity:** Writes spread across leaders as long as they mostly touch different keys. Routing users to their home region also cuts down collisions.
* **Fits offline use:** A device can accept writes while disconnected and sync them later once it reconnects.

### Cons

* **Write conflicts:** Concurrent edits to the same row can collide. This pushes conflict resolution into your schema, merge functions, or application code.
* **Weak global guarantees:** Uniqueness checks, sequences, foreign keys, and multi-row transactions are hard. Two leaders can reserve conflicting values at the same time before they hear about each other.
* **Application invariants break:** Two leaders can both approve the last seat on a flight or the last unit of stock before replication catches up. Compensating workflows or single-region routing are often safer than raw concurrent writes.
* **Duplicate side effects:** Even when replicas eventually match on data values, side effects (like emails, webhooks, or billing events) may already have fired twice if deduplication is missing.
* **Operational complexity:** Topology loops, schema drift, and hard-to-debug divergence make this the most complex of the three replication topologies.

### Watch-outs

* **Avoid unnecessary complexity:** Use multi-leader only when you truly need local writes in several places at once.
* **Home-region routing:** Where possible, route each key or user to a single home region so most data behaves like single-leader. This drastically reduces the number of conflicts you have to resolve.

<div align="center">
  <img src="diagrams/multi_leader_replication.svg" width="1200" />
</div>

<br>

---

## Leaderless (Dynamo-style)

There is no single primary node for writes. Any eligible replica (or a coordinator acting for the client) sends reads and writes directly to a subset of replicas. It then uses quorum math and version metadata to decide which answer is freshest.

* **How it works in practice:** You pick a replication factor `N`, a write quorum `W`, and a read quorum `R`. Requiring `R + W > N` makes the read set and write set overlap on at least one node, which helps surface recent writes.
* **Best for:** Large key-value and wide-column stores (Cassandra, DynamoDB-style systems, Riak) that need very high write availability, horizontal scale, and multi-datacenter operation.
* **Pros:**
  * **No failover:** There is no leader to elect, so a node failure does not pause writes as long as the quorum is still reachable.
  * **High write availability:** Writes keep succeeding through node and network failures, and sloppy quorums extend that further.
  * **Tunable consistency:** `R` and `W` can be set per workload or per query. Higher `W` favors durability, while lower `W` favors write speed.
  * **Tolerates slow nodes:** Requests go to several replicas and complete when the fastest required ones answer, so one slow node does not stall the request.
  * **Scales horizontally:** Data is partitioned and replicated across many nodes with no single bottleneck.
* **Cons:**
  * **Eventual consistency by default:** Reads can return stale data even with quorums (concurrent writes, sloppy quorums, partial write failures).
  * **Conflicts need resolving:** Concurrent writes require last-write-wins, version vectors, or application merge, and last-write-wins can silently drop writes.
  * **Weak support for strong invariants:** Distributed transactions, foreign keys, and global uniqueness are much harder to enforce than in single-leader systems.
  * **Repair overhead:** Read repair, hinted handoff, and anti-entropy add background load and operational tuning.
  * **Tail latency:** A quorum has to wait on slow replicas or straggler repairs, and `R > 1` makes every read more expensive.
* **Watch-outs:** Pick `R` and `W` with the failure cases in mind. `R + W > N` is necessary for fresh reads but not sufficient (see Quorums and repair).

<div align="center">
  <img src="diagrams/leaderless_replication.svg" width="1200" />
</div>

<br>

---

## Topology comparison

| Topology | Who accepts writes | Conflicts | Consistency | Failure handling | Best for |
| --- | --- | --- | --- | --- | --- |
| **Single-leader** | One leader | None at the replication layer | Strong on the leader; followers can be stale | Failover and promotion needed | General OLTP, read-heavy apps |
| **Multi-leader** | Several leaders, usually one per region | Frequent; need a resolution strategy | Eventual across leaders | Each region keeps working; reconcile later | Multi-region active-active, offline-first |
| **Leaderless** | Any replica (quorum) | Possible; resolved by versions or merge | Tunable via `R` and `W`; eventual by default | No failover; repair in the background | High-availability key-value and wide-column stores |

---

## Synchronous vs asynchronous vs semi-synchronous replication

Sync mode is a per-commit durability contract, not a topology. You pair it with single-leader replication (and sometimes quorum or multi-leader setups) to decide how many copies must confirm a write before the client gets an acknowledgment.

### Asynchronous replication

* **How it works:** The leader writes the change to its local log, returns success to the client, and ships log records to followers in the background.
* **Best for:** High-write feeds, analytics ingestion, or cross-region reads where a few seconds of lag is acceptable and write speed matters most.
* **Pros:**
  * **Lowest write latency:** The client never waits for a follower.
  * **Leader stays available:** Slow, distant, or failed followers do not block commits.
  * **Cheap cross-region copies:** Followers across regions add no latency to the commit path.
  * **High throughput:** The leader is limited by its own disk and CPU, not by the slowest replica.
* **Cons:**
  * **Data loss on failover:** Acknowledged writes that never reached a follower are lost if the leader crashes, so Recovery Point Objective (RPO) is greater than zero and hard to bound.
  * **Stale reads:** Followers lag, which causes read-your-writes and monotonic-read anomalies.
  * **Lagging followers make poor failover targets:** The more lag, the more writes you lose on promotion.
* **Watch-outs:** Monitor lag and set an alert threshold so you know how much data a failover would cost.

### Semi-synchronous replication

* **How it works:** The leader waits for at least one designated follower to receive (and sometimes flush) the log before acknowledging the client. Most engines configure a timeout so the cluster can fall back to async mode if the replica stalls.
* **Best for:** Single-region or nearby-zone setups that want stronger failover safety without waiting on every replica in the fleet.
* **Pros:**
  * **No loss on a single failure:** At least one other node has every acknowledged write, so losing the leader alone does not lose committed data.
  * **Cheaper than full sync:** The commit waits for one follower, not all of them.
  * **Good failover target:** The designated follower is always close to current, so promotion loses little or nothing.
* **Cons:**
  * **Added write latency:** Every commit pays at least one network round trip to that follower.
  * **Silent downgrade:** If the engine falls back to async on timeout, durability quietly drops to async until the follower returns.
  * **Blocking without fallback:** If fallback is disabled, losing the sync follower can stall writes.
  * **Other followers still lag:** Only the designated follower is guaranteed current.
* **Watch-outs:** Timeout fallback trades durability for availability. If the sync follower dies and the system silently drops back to async, a follow-up leader crash can still lose data.

### Synchronous replication

* **How it works:** The leader blocks the commit acknowledgment until a required quorum (or all replicas) confirms the write is durable.
* **Best for:** Financial ledgers, inventory reservations, or payment state where losing a committed write on failover is unacceptable.
* **Pros:**
  * **Strongest durability:** Committed writes survive the loss of the leader (RPO of zero for the required replicas).
  * **Current replicas:** Synchronous followers are up to date, so reads from them are not stale.
  * **Safe failover:** Promoting a synchronous follower loses no committed data.
* **Cons:**
  * **Highest write latency:** Commit time is bounded by the slowest required acknowledgment.
  * **Lower availability:** If a required replica is down or unreachable, writes stall until quorum is restored or the configuration changes.
  * **Poor fit across regions:** Round-trip time alone can make writes feel sluggish.
  * **Tail latency:** One slow disk, network hiccup, or Garbage Collection (GC) pause on a required replica raises p99 write latency.
* **Watch-outs:** Keep the set of required replicas small and close together, and do not make every read replica synchronous.

### Practical tuning notes

* **Ack on flush vs. ack on apply:** Waiting only until a follower writes to its log is much faster than waiting until it replays rows into tables and indexes.
* **Selective sync sets:** You do not have to make every read replica synchronous. Keeping reporting or analytics replicas async protects your write path from slow queries.
* **Write amplification on failure:** When a sync replica drops out, remaining nodes often absorb extra retry, catch-up, and failover traffic right when latency is already tight.

### Comparison table

| Mode | What commit waits for | Failure and data-loss behavior | Latency and availability trade-offs |
| --- | --- | --- | --- |
| **Asynchronous** | Leader writes its local log and acks immediately | Leader crash before shipping can lose recently committed writes | Lowest write latency; stays up even if replicas are slow or down |
| **Semi-synchronous** | Leader plus at least one designated replica acks (often with timeout fallback) | Better durability than pure async; fallback to async can still lose data on failover | Modest latency bump; if fallback is disabled, losing sync targets blocks writes |
| **Synchronous** | Leader plus quorum or all replicas ack before commit | Strongest durability for committed writes across failover | Highest tail latency (bounded by the slowest required ack); stalls if quorum is lost |

<div align="center">
  <img src="diagrams/sync_async_semisync_replication.svg" width="1200" />
</div>

<br>

--- 

## Replication methods

Sync mode decides when a write is acknowledged. The replication method decides what the leader actually ships to followers.

### Statement-based replication

* **How it works:** The leader logs the exact SQL statement (`INSERT`, `UPDATE`, `DELETE`) and replays that same statement on each follower.
* **Best for:** Deterministic workloads where one statement updates many rows, such as large bulk updates.
* **Pros:**
  * **Compact log:** One statement touching thousands of rows ships as a single query string.
  * **Human-readable:** The log is easy to inspect and audit.
  * **Low network and disk cost:** Bulk changes generate very little replication traffic.

* **Cons:**
  * **Non-determinism:** Functions like `NOW()`, `RAND()`, and `UUID()` can produce different values on followers.
  * **Order and side-effect sensitivity:** Auto-increment IDs, triggers, stored procedures, and statements without a deterministic order (such as `LIMIT` without `ORDER BY`) can diverge.
  * **Hard to guarantee identical results:** Many modern engines have moved to row-based or mixed formats because of these risks.

* **Watch-outs:**
  * **Keep statements deterministic:** If you must use statement-based replication, avoid non-deterministic functions and unordered writes. Monitor followers regularly for data drift.

---

### WAL shipping (physical replication)

* **How it works:** The leader ships raw Write-Ahead Log (WAL) frames containing byte-level changes to disk pages. Followers apply those bytes directly to match the leader's physical layout.
* **Best for:** Hot standbys, full-database read replicas, and disaster recovery.
* **Pros:**
  * **Exact copy:** The follower is a byte-for-byte replica, so there is no ambiguity about what changed.
  * **Very fast and low overhead:** The leader skips SQL parsing and row decoding.
  * **Faithful for disaster recovery:** It reuses the same log the engine already writes for crash recovery.

* **Cons:**
  * **Tightly coupled:** Followers need matching engine versions, CPU architecture, and storage formats. This makes major-version upgrades harder.
  * **All or nothing:** You cannot filter individual tables or replicate straight into a different database engine.
  * **Identical layout required:** Followers cannot maintain their own custom indexes or table layouts.
  * **Replay conflicts:** Long-running read queries on a follower can collide with log replay. The engine either cancels the query or pauses replication.

* **Watch-outs:**
* **Plan upgrades separately:** Use logical replication or a rolling failover for major upgrades instead of upgrading a physical follower in place.

---

### Logical (row-based) replication

* **How it works:** The leader decodes committed transactions into row-level changes (`INSERT`, `UPDATE`, `DELETE`) using a self-contained format. Each event carries actual column values instead of raw disk page offsets.
* **Best for:** Selective table replication, zero-downtime major version upgrades, and Change Data Capture (CDC) into analytics stores or queues.
* **Pros:**
  * **Decoupled from storage layout:** Source and target can run different engine versions, database types, or index sets.
  * **Selective replication:** You can replicate only specific tables, columns, or rows.
  * **Enables CDC and upgrades:** Row events feed warehouses, caches, and event queues cleanly. This also unlocks zero-downtime major upgrades.
  * **Flexible subscribers:** Subscribers can maintain their own indexes and handle local writes when configured carefully.

* **Cons:**
  * **Higher CPU overhead:** Decoding WAL into row events adds extra work on the source database.
  * **Large replication streams:** Bulk updates or transactions touching millions of rows generate heavy event streams that can delay apply on the subscriber.
  * **Incomplete coverage:** Sequences usually do not replicate automatically. Data Definition Language (DDL) changes like `ALTER TABLE` can lock tables, break subscribers, or cause schema drift if not coordinated.
  * **Initial sync needed:** A new subscriber requires a full initial snapshot before it can start following the live stream.

* **Watch-outs:**
  * **Coordinate schema and sequences:** Always roll out schema changes carefully across subscribers. Verify sequence values after any cutover so new writes do not collide with existing IDs.

---

### Position tracking and lag controls

* **Log Sequence Number (LSN) and Global Transaction Identifiers (GTID):** Replicas use `LSN` offsets or `GTID` sets to resume cleanly after disconnects, verify catch-up state, and avoid replaying duplicate transactions.
* **Backpressure and throttling:** When followers fall behind, teams rate-limit bulk writes, batch shipping frames, or shed non-critical reads. This keeps lag from causing disk exhaustion or failover storms.

### Comparison table

| Method | What gets shipped | Biggest strength | Main limitation |
| --- | --- | --- | --- |
| **Statement-based** | SQL text of the write query | Small payload for bulk updates | Non-deterministic functions cause drift |
| **WAL shipping (physical)** | Raw byte-level disk page changes | Fastest and simplest for disaster recovery | Locked to same engine version and layout |
| **Logical (row-based)** | Decoded row values and event types | Flexible for CDC, filtering, and upgrades | Higher CPU overhead and DDL friction |

<div align="center">
  <img src="diagrams/replication_methods.svg" width="1200" />
</div>

<br>
