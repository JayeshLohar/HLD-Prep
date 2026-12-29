# Lag, failover and conflicts

<!--
Covers:
- Replication lag and its effects: read-your-writes, monotonic reads, consistent prefix reads, read-routing patterns, write amplification and fan-out
- Failover: automatic vs manual, promoting a replica, data loss risks, thundering herd after failover
- Split brain: why it is dangerous, fencing tokens, leases, quorum elections, STONITH
- Conflict resolution: last-write-wins, version vectors, CRDTs, application-level merge, multi-leader traps
-->

## Replication lag and its effects

In asynchronous and semi-synchronous replication, followers apply writes after the leader has already committed them. That delay is replication lag. It is usually milliseconds in healthy clusters, though network spikes, heavy writes, or long queries on a follower can stretch it to seconds or minutes.

* **Where it applies:** The anomalies below show up in any setup where a read can be served by a copy that has not received the latest write, not only in single-leader systems.
  * **Single-leader:** The classic case. Reads sent to asynchronous or semi-synchronous followers can trail the leader. Only the synchronous follower is guaranteed to be current, and reading from the leader is always current.
  * **Multi-leader:** Each leader applies its own region's writes immediately and receives other regions' writes later. A user who writes in one region and reads from another can miss their own update or see events out of order.
  * **Leaderless:** Even with `R + W > N`, a read can return stale data under sloppy quorums, partial write failures, or before read repair and anti-entropy have caught up a replica. Strong guarantees depend on the quorum settings, and they are not automatic.
* **What causes it:**
  * Write bursts or bulk jobs that produce log faster than followers can replay (replay is often single-threaded or less parallel than the leader's write path).
  * Slow or congested network links, especially across regions.
  * Long-running queries or locks on a follower that block log replay.
  * Followers sized smaller than the leader, or busy serving heavy read traffic.
* **How to measure it:** Compare the leader's current log position with the follower's applied position (`LSN` or `GTID` difference), or read the engine's lag metric (such as seconds behind the leader). Alert on both a lag threshold and a growing trend, because steadily rising lag means the follower will never catch up.
* **Why it matters:** Lag turns every follower read into a possibly stale read. The three anomalies below are the user-visible forms of that staleness, and lag also widens the window of writes that can be lost if the leader fails (see Failover).

### Read-your-writes consistency

* **The problem:** A user updates their profile, refreshes the page, and hits a lagging follower that has not replayed the update yet. To the user, their save looks lost. The same effect appears across devices, where a write on a phone is missing on a laptop that reads from a different replica.
* **How to fix it:** Route reads to the leader for data the user may have just modified, such as their own profile. You can also track the timestamp or Log Sequence Number (LSN) of the last write and send reads to the leader for a short window (for example, one minute). Another option is passing the write's LSN to the replica so it waits until it catches up before answering.
* **Watch out:** Reading your own data from the leader only works if the client can tell which data is "its own". For cross-device consistency, keep the last-write timestamp or LSN on the server (per user), not in a single device's session.

### Monotonic reads

* **The problem:** A user refreshes twice and lands on a caught-up replica first, then a lagging replica second. They see a comment appear and then vanish, making time look like it moved backward.
* **How to fix it:** Pin each user to a consistent replica using session stickiness or hashing their user ID to a replica node. If that replica goes down, reroute the user to another replica.
* **Watch out:** Monotonic reads is weaker than read-your-writes. It only promises that a user never sees data go backward, not that they see their own latest write.

### Consistent prefix reads

* **The problem:** Related writes happen in a clear causal order, such as a question followed by an answer. If they land on different partitions or travel across replication streams at different speeds, a reader can see the answer before the question. This is often called a causal violation, such as seeing a reply before the parent comment it answers.
* **How to fix it:** Keep causally related writes on the same partition so they replicate in order together. If cross-partition ordering is required, use causal tracking (such as version vectors or logical clocks) to hold dependent events until their prerequisites arrive.
* **Where it shows up:** Mostly in sharded systems, because within one partition a single replication log already preserves write order.

### Read-routing patterns

These are the building blocks the fixes above are made from. They assume a single leader with followers. The same ideas carry over to the other topologies with different mechanics:

* **Multi-leader:** Pin a user to their home region's leader (the equivalent of leader pinning), and carry a version token or logical clock so another region can wait for that write before serving the read.
* **Leaderless:** Raise `R` or `W` so reads overlap the latest write, or use quorum reads for the sensitive keys. Version metadata on the record lets the coordinator pick the newest value.

#### Leader-pinning window

* **How it works:** After a write, route that user's reads back to the leader for a short grace period (such as a few seconds, sized above typical lag).
* **Pros:** Very simple, and it gives read-your-writes without any client changes.
* **Cons:** Sends extra read load to the leader, and a fixed window can be too short during a lag spike.

#### Watermarks and LSN tokens

* **How it works:** Return a Log Sequence Number (LSN) or version token with the write response. The client sends it with later reads, and a replica either waits until it has applied that position or declines so the request goes to the leader.
* **Pros:** Precise read-your-writes without pinning everything to the leader, and the leader is used only when a replica cannot catch up in time.
* **Cons:** Needs client and proxy support to carry the token, and replicas may add wait time before answering.

#### Session stickiness

* **How it works:** Pin a user session to one replica so repeat refreshes stay on a consistent view instead of bouncing across lagging nodes.
* **Pros:** Gives monotonic reads cheaply and keeps that replica's cache warm for the user.
* **Cons:** Load can become uneven, and the user still sees data move back if their replica fails and they move to a more lagged one.

#### Lag-aware routing

* **How it works:** The load balancer or proxy stops sending reads to any replica whose lag exceeds a threshold, and falls back to the leader if all replicas are too far behind.
* **Pros:** Protects every user from badly stale replicas, and needs no per-user state.
* **Cons:** Depends on accurate lag measurement, and it can shift sudden load onto the leader.

### Write amplification and fan-out

Every follower multiplies the work a single write causes, so the replication topology itself can become a source of lag.

* **Fan-out multiplier:** Replicating to `N` nodes multiplies network egress, log shipping, and disk flushes across the cluster. The leader (or a relay follower) has to push the same log stream `N` times, so adding followers can slow every one of them. Cascading replication, where followers feed other followers, reduces the load on the leader at the cost of extra lag on the downstream tier.
* **Jitter across regions:** Inter-region links have higher baseline round-trip time and packet loss, so tail latency spikes propagate further than in a single rack. A cross-region follower also stretches the slowest path for any synchronous or semi-synchronous commit.
* **Operational controls:** Batching commits and compressing log streams cut network and disk cost per write. Alert on lag thresholds and growing lag trends, and throttle bulk writes when followers fall behind.

<div align="center">
  <img src="diagrams/replication_lag_effects.svg" width="1200" />
</div>

<br>

---

## Failover

Failover is the process of promoting a healthy follower to take over as the new leader when the current leader becomes unavailable.

### Manual vs. automatic failover

#### Manual failover

* **How it works:** An operator investigates an alert, confirms the leader is truly dead, and runs the promotion step.
* **Best for:** Systems where a wrong promotion is more costly than a longer outage, and teams that want a human to confirm the cause first.
* **Pros:**
  * **Avoids false promotions:** A person can tell a brief network blip or GC pause from a real failure.
  * **Controlled data-loss decisions:** The operator can check replication positions and pick the best candidate.
  * **Simple tooling:** There is no failure detector or election logic to build and trust.
* **Cons:**
  * **Longer Recovery Time Objective (RTO):** A human has to wake up, diagnose, and act.
  * **Human error:** Mistakes under pressure can make the outage worse.
  * **Not scalable** across many databases or around the clock.

#### Automatic failover

* **How it works:** A monitoring system detects missed heartbeats, picks a new leader, and reconfigures clients to route writes there.
* **Best for:** Systems with strict availability targets and many databases to operate.
* **Pros:**
  * **Fast recovery:** Seconds instead of minutes, with no human in the loop.
  * **Consistent behavior:** The same procedure runs every time, including at night.
  * **Scales operationally** across large fleets.
* **Cons:**
  * **False alarms:** A GC pause or network stall can trigger an unnecessary failover.
  * **Cascading failures:** Failing over under load can overload the new leader and trigger more failovers.
  * **Split-brain and data-loss risk** if the old leader is not fenced before promotion.
  * **Needs careful tuning:** Timeouts, quorum for the monitors, and promotion rules all have to be right.

### Promoting a replica

* **Detecting failure:** Most systems rely on heartbeat timeouts. A leader that hits a long Garbage Collection (GC) pause or a brief network stall can look dead even while it is still running. Setting the timeout too short causes false failovers, while setting it too long lengthens the outage, so teams tune it against normal pause and latency spikes and often require several monitors to agree.
* **Choosing the new leader:** The best candidate is usually the follower with the most up-to-date replication position (`LSN` or `GTID`) to minimize lost writes.
* **Reconfiguring clients and followers:** Once promoted, clients must send writes to the new leader, and remaining followers must start streaming from it. Old leaders that later recover must rejoin as followers rather than resuming writes.

### Data loss risks during promotion

* **Unreplicated writes (promotion lag):** With asynchronous replication, writes acknowledged by the old leader may not have reached the newly promoted follower. A follower that is far behind loses more of them. Those writes are lost or discarded when the old leader rejoins. Catching up or draining the old leader's logs before cutover, or using semi-synchronous replication, reduces that risk.
* **Primary key reuse:** If discarded writes had generated auto-increment IDs, external caches or downstream systems may still reference IDs that the new leader ends up reassigning to completely different rows.

### Handling the thundering herd after failover

* **Cold caches:** A newly promoted follower often does not have the same hot working set in RAM as the old leader. Immediate production traffic can trigger a spike in disk reads and slow down the entire application.
* **Connection storms:** When clients detect a failover, thousands of retries and reconnects can hit the new leader at the same instant. Using jittered exponential backoff, connection pooling, and pre-warmed standby replicas keeps the cutover stable.

<div align="center">
  <img src="diagrams/failover.svg" width="1200" />
</div>

<br>

---

## Split brain

Split brain happens when a network partition or long pause isolates the old leader from the rest of the cluster, and a new leader is promoted while the old leader still believes it is in charge.

### Why it is dangerous

* **Diverging histories:** Clients on each side of the partition send writes to different leaders. The two nodes accept conflicting updates independently, making reconciliation painful once the network heals.
* **Silent data corruption:** If the cluster lacks conflict resolution, simply overwriting one side drops committed transactions.
* **Zombie leaders:** An old leader that wakes up from a long GC pause may keep acting as leader and send stale writes to storage or shared resources, even though a new leader has already taken over.

### How to prevent it

#### Fencing tokens

* **How it works:** Every leadership term carries a monotonically increasing epoch or term number (for example, `epoch 41` then `epoch 42`). Storage engines and shared resources reject any write carrying an older token.
* **Pros:**
  * **Safe even if the old leader is alive:** A stale leader is stopped at the resource, not just told to stop.
  * **Independent of clocks:** Ordering comes from the token, so clock drift does not matter.
  * **Works with late packets:** Delayed writes from a zombie leader are rejected.
* **Cons:**
  * **Needs resource support:** The storage or service being written to must check the token.
  * **Extra coordination:** Tokens are usually issued by a consensus service.

#### Leases

* **How it works:** Short-lived time leases limit how long an old leader assumes authority. A leader that cannot renew its lease must stop accepting writes.
* **Pros:** Simple to reason about, and the leader steps down on its own when it loses contact.
* **Cons:** Depends on reasonably accurate clocks, and a paused leader may not notice that its lease has expired. Fencing tokens remain the real safety net.

#### Quorum-based elections

* **How it works:** A leader can only stay elected or accept writes if it can reach a majority (quorum) of control-plane nodes. In a network partition, the minority side cannot form a quorum and steps down.
* **Pros:** At most one leader can exist at a time, and it scales with standard consensus protocols.
* **Cons:** Needs an odd number of nodes (at least three) and stops writes on the minority side during a partition.

#### STONITH (Shoot The Other Node In The Head)

* **How it works:** In some high-availability setups, the cluster explicitly powers off or isolates an unresponsive node via hypervisor or power controls before promoting a replacement.
* **Pros:** Guarantees the old leader cannot write, regardless of its state.
* **Cons:** Needs reliable out-of-band power or hypervisor control, and a wrongly fenced node means an unnecessary outage.

<div align="center">
  <img src="diagrams/split_brain.svg" width="1200" />
</div>

<br>

---

## Conflict resolution

When multiple nodes can accept writes independently (as in multi-leader or leaderless systems), concurrent edits to the same key will eventually collide.

### Why conflicts are harder than they look

* **Causal order is ambiguous:** Two edits in different regions can happen before either node hears about the other, so neither one happened "before" the other. Wall clocks cannot reliably tell you which one the user intended.
* **Concurrent is not the same as simultaneous:** Two writes are concurrent whenever neither writer had seen the other's write, even if they happen minutes apart. That is the case every strategy below has to handle.

### Last-write-wins (LWW)

* **How it works:** Each write carries a timestamp, and the replica keeps whichever write has the highest timestamp while discarding the others.
* **Best for:** Data where losing an occasional concurrent update is acceptable, such as caches, session data, or last-seen timestamps.
* **Pros:**
  * **Simple:** No extra metadata or merge logic.
  * **Always converges:** Every replica ends with the same value.
  * **Low overhead** in storage and CPU.
* **Cons:**
  * **Silent data loss:** Wall clocks drift across servers, so LWW can drop a genuinely newer write if its node's clock was behind.
  * **Unfair to concurrent writes:** One of two valid updates is always discarded, even though both were intended.
  * **Clock-skew attacks and accidents:** A node whose clock runs ahead can overwrite many newer writes.

### Version vectors

* **How it works:** Replicas track a counter per node (a vector) to tell whether one update strictly happened after another or whether two updates happened concurrently. Dotted version vectors refine this to avoid false siblings when many clients write through the same node.
* **Best for:** Systems that must not lose concurrent updates, and can hand conflicting versions to the application.
* **Pros:**
  * **Accurate causality:** It tells true concurrency from "happened after".
  * **No silent overwrites:** Concurrent writes are preserved as siblings until resolved.
  * **No clock dependence.**
* **Cons:**
  * **Metadata grows** with the number of writers.
  * **Pushes work to the reader or application:** Someone has to merge the siblings.
  * **More complex** to implement and debug than timestamps.

### Conflict-free Replicated Data Types (CRDTs)

* **How it works:** Data structures built with mathematical merge rules (such as taking the maximum value or the union of sets) so replicas converge to the same state regardless of the order updates arrive.
* **Best for:** Counters, sets, tags, and collaborative editing.
* **Pros:**
  * **Automatic convergence:** Merges are deterministic and need no coordination.
  * **Lock-free:** Replicas can accept writes independently, even when offline.
  * **No lost updates** for the supported operations.
* **Cons:**
  * **Weak for strict invariants:** They cannot enforce global uniqueness or non-negative account balances.
  * **Metadata and tombstones:** Deleted items leave tombstones that consume memory until they are compacted.
  * **Limited data models:** You must express your data using the available types.

### Application-level merge

* **How it works:** The database detects a conflict and either stores both conflicting versions (siblings) for the client to resolve on the next read, or invokes custom application code on write to merge them.
* **Best for:** Data with real business rules for merging, such as shopping carts or documents.
* **Pros:**
  * **Full control:** You can apply exact business logic, such as taking the union of cart items.
  * **No arbitrary loss:** Both versions are visible to the merge code.
* **Cons:**
  * **Extra application complexity:** Merge code has to be written and kept correct.
  * **Hard to test:** Edge cases around duplicate side effects and repeated merges are easy to miss.
  * **Reads become more complex** when siblings are returned to the client.

### Multi-leader traps

These are failure modes specific to multi-leader setups that sit alongside conflict resolution.

* **Topology loops:** Star, ring, or mesh setups need origin tags or cycle checks so a change from Region A to Region B does not bounce back as a new write. Without them, a single write can circulate forever or be applied twice.
* **Schema and DDL drift:** Running `ALTER TABLE` or index builds independently across leaders can cause lockouts or incompatible versions during replication. Roll out schema changes in a compatible order (for example, add a nullable column first), and avoid changes that older versions of the schema cannot replicate.

### Conflict resolution comparison

| Strategy | How winners are chosen | Biggest strength | Main limitation |
| --- | --- | --- | --- |
| **Last-write-wins (LWW)** | Highest timestamp wins | Simple and automatic convergence | Clock skew can silently drop valid writes |
| **Version vectors** | Causal tracking per node | Spots true concurrent edits accurately | Metadata grows with writer count |
| **CRDTs** | Mathematical merge rules | Lock-free convergence for sets and counters | Weak fit for strict invariants; tombstone growth |
| **Application-level merge** | Custom code or sibling reads | Matches real business rules | Adds complexity and edge-case risk in app code |

<div align="center">
  <img src="diagrams/conflict_resolution.svg" width="1200" />
</div>
