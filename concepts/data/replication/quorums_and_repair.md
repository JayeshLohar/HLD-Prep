# Quorums and repair

<!--
Covers:
- Quorum reads and writes (R + W > N), sloppy quorum, hinted handoff
- Why a lower W favors write speed, and why quorum math breaks in production
- Tombstones and zombie data
- Read repair, anti-entropy with Merkle trees
-->

## Quorum reads and writes (R + W > N), sloppy quorum, hinted handoff

### Quorum variables

* **N (replica count):** The total number of servers that store a copy of a key. For example, `N = 3` means three nodes hold that data.
* **W (write quorum):** The number of servers that must confirm a write before the client receives a success response.
* **R (read quorum):** The number of servers the coordinator asks during a read before returning a result to the client.

### How the overlap rule works

* **R + W > N:** Choosing `R` and `W` so their sum exceeds `N` guarantees that the read set and write set overlap on at least one node.
* **Common example:** With `N = 3`, setting `W = 2` and `R = 2` gives `2 + 2 = 4 > 3`. Every read touches at least one node that saw the latest write.
* **Picking the freshest value:** Nodes attach version metadata to each record. When the coordinator gets responses from `R` replicas, it compares versions and returns the newest one.
* **Pros:**
  * **Tunable:** You can trade consistency, latency, and availability by adjusting `R` and `W` per workload or per query.
  * **Fault tolerant:** With majority quorums, the cluster keeps reading and writing while a minority of replicas are down.
  * **No leader needed:** Any node can act as the coordinator, so there is no failover step.

* **Cons:**
  * **Slowest-node latency:** Every request waits on `R` or `W` replies. Stragglers raise tail latency.
  * **Fresh reads are not guaranteed:** Overlap only guarantees that a read touches the latest write. It does not guarantee a linearizable or conflict-free result.
  * **Higher cost with larger quorums:** Larger `R` and `W` values mean more network traffic and more work per request.

### Why a lower W favors write speed

A write finishes as soon as the slowest required acknowledgment in `W` arrives.

* **Fewer nodes to wait on:** With `W = 1`, the coordinator only waits for the fastest single replica to save the value. With `W = 3`, it waits for all three.
* **Lower tail latency:** In real clusters, one node is often slower due to disk flushes, Garbage Collection (GC) pauses, or network jitter. A smaller `W` makes it easier to dodge that slow node.
* **Less blocking on outages:** If one replica is temporarily stuck, `W = 1` can still succeed on another healthy copy instead of failing the write.
* **The read trade-off:** Lowering `W` shifts work to reads. With `N = 3` and `W = 1`, keeping `R + W > N` requires `R = 3`. This slows reads and increases sensitivity to stragglers.
* **Tuning by workload:** Write-heavy ingestion often uses `W = 1` with `R = N`. Read-heavy workloads often flip this to `W = N` with `R = 1`. Balanced workloads use majority quorums (`W = R = N/2 + 1`) so either side can lose a minority of nodes.

### Sloppy quorum

* **How it works:** A strict quorum only succeeds if a write reaches `W` of the key's designated `N` home replicas. With a sloppy quorum, when a home replica is down or partitioned, the cluster accepts the write on a healthy fallback node outside the normal `N` set. This keeps writes available.
* **Best for:** Systems that must keep accepting writes through node failures and partitions, and can live with eventually consistent reads.
* **Pros:**
  * **Higher write availability:** Writes still succeed even when several home replicas are unreachable.
  * **Smoother failures:** Clients see fewer write errors during outages and rolling restarts.
  * **Lower tail latency:** The coordinator can use a fast fallback node instead of waiting on a slow home replica.

* **Cons:**
  * **Gives up strict overlap:** A later read hitting only the original `N` nodes can miss that write until the data moves back. `R + W > N` no longer guarantees a fresh read.
  * **More repair work:** Writes sitting on fallback nodes must be handed back via hinted handoff or repaired later.
  * **Harder to reason about:** Consistency depends on which nodes happened to be reachable at write time.

* **Watch-outs:**
  * **Use strict quorums when needed:** If a key requires read-your-writes or strong consistency, use strict quorums for that key.

### Hinted handoff

* **How it works:** When a fallback node accepts a write during a sloppy quorum, it attaches a small note (a hint) showing which home replica was supposed to receive it. Once that original home replica comes back online, the fallback node replays the hinted writes and deletes its local hints.
* **Best for:** Short outages and rolling restarts where the missing replica returns quickly.
* **Pros:**
  * **Fast catch-up:** A returning replica receives only the writes it missed instead of rebuilding from scratch.
  * **Preserves write availability:** Data stays durable during a sloppy quorum without dropping the write.
  * **Low overhead:** Hints cost very little when outages are brief.

* **Cons:**
  * **Limited to short outages:** If a node stays down for hours or days, hints can pile up and exhaust disk space. Databases cap hint retention to prevent this.
  * **Hints can be lost:** If the fallback node fails before replaying, the write is not handed back.
  * **Not a full repair:** It only covers writes that the fallback node saw. Anti-entropy is still needed for complete convergence.

* **Watch-outs:**
  * **Cap your hint window:** Set a hint retention limit and rely on anti-entropy for longer outages.

### Why quorum math breaks in production

`R + W > N` guarantees that a read set touches a node that saw the latest write. It does not guarantee a linearizable or conflict-free result.

* **Concurrent updates:** Two clients write to the same key at nearly the same time on different replicas. Without version vectors or causal tracking, nodes can disagree on order. A read may return conflicting siblings or silently pick the wrong winner.
* **Clock skew:** If a database uses wall-clock timestamps to pick a winner, a node whose clock is ahead can overwrite a newer write from a node whose clock is behind.
* **Overlapping node failures:** If enough replicas crash or lose network reachability before repairs finish, the remaining read and write sets may no longer share a live node.
* **Partial write failures:** A write that reaches fewer than `W` nodes is reported as failed to the client. However, it is not rolled back. The nodes that did store it keep the value, so later reads can return a write the client thinks failed.
* **Writes racing with reads:** A read that overlaps an in-flight write can see the old value on one replica and the new value on another. A quorum read alone does not give read-after-write ordering across clients.

### Tombstones and zombie data

* **How it works:** Leaderless stores usually represent deletes as tombstones (delete markers) rather than erasing bytes right away. This lets the delete replicate to every replica like a normal write. Tombstones stay for a grace period and are then removed by garbage collection (`GC`).
* **Pros:**
  * **Deletes replicate like writes:** Repair and anti-entropy carry delete markers to every replica.
  * **Safe against missed deletes:** A replica that was temporarily down can still learn about the delete during the grace period.

* **Cons:**
  * **Zombie data:** If a replica misses a delete and recovers after tombstone `GC`, old rows can resurrect.
  * **Storage and read cost:** Tombstones consume disk space and slow down range scans until compaction removes them.
  * **Operational discipline:** Repair must finish on every replica before the grace period expires.

* **Watch-outs:**
  * **Size the grace period safely:** Keep the tombstone grace period longer than your longest expected outage and your repair interval.

<div align="center">
  <img src="diagrams/quorum_sloppy_hinted_handoff.svg" width="1200" />
</div>

<br>

---

## Read repair, anti-entropy with Merkle trees

### Read repair

* **How it works:** Read repair happens right inside normal client reads. When a coordinator asks `R` replicas for a key, it compares the returned versions. If some replicas have older data, the coordinator returns the newest version to the client and writes that winning value back to the stale replicas so they catch up.
* **Best for:** Keeping frequently read keys fresh without running extra background jobs.
* **Pros:**
  * **Cheap:** It reuses normal client reads to detect and fix stale replicas without running separate scan traffic.
  * **Self-healing for hot keys:** Frequently read keys get updated to the latest value across replicas the fastest.
  * **No scheduling:** There is no background sweep to schedule or tune.

* **Cons:**
  * **Blind spot for cold keys:** Data that rarely gets read can stay stale for a long time because nothing triggers a read repair on it.
  * **Read latency trade-off:** Waiting for stale replicas to update slows down the client read. Running the write-back asynchronously avoids that delay, though it leaves a brief window of staleness.
  * **Limited visibility:** It only fixes keys that a client actually asks for. It cannot spot missing or corrupted rows that no replica returns.

* **Watch-outs:**
  * **Always pair with anti-entropy:** Read repair alone is not enough because cold data will never converge on its own.

---

### Anti-entropy with Merkle trees

* **How it works:** Anti-entropy is a background job that compares replicas on a schedule and fixes drift, even for keys nobody has read recently. Sending whole tables across the network just to find a few mismatched rows wastes bandwidth and disk I/O, so replicas compare Merkle trees instead. A Merkle tree hashes small key ranges at the bottom (leaves), then hashes pairs of child hashes up to a single root hash. Two replicas compare their root hashes first. If the roots match, the entire key range is identical. If they differ, the replicas walk down only the branches that disagree until they pinpoint the exact mismatched keys.
* **Best for:** Catching long-term drift, dropped hints, stale cold data, and silent corruption across large datasets.
* **Pros:**
  * **Covers cold data:** It repairs keys that read repair never touches.
  * **Efficient comparison:** Replicas only inspect branches that differ, so network traffic scales with the number of mismatches rather than the total dataset size.
  * **Catches silent corruption:** It finds bit rot and divergence that normal replication and hinted handoff miss.

* **Cons:**
  * **CPU and memory cost:** Building and maintaining Merkle trees adds overhead during normal writes.
  * **Steady background load:** Reading data to build trees adds disk and network pressure that can slow down live traffic.
  * **Not instant:** Because repair runs on a schedule, stale data can linger until the next sweep finishes.
  * **Frequent rebuilds:** Heavy write bursts or range splits require rebuilding trees before comparisons stay accurate.

* **Watch-outs:**
  * **Throttle and schedule smartly:** Run anti-entropy during off-peak hours and limit its bandwidth so it does not compete with user traffic. Make sure every full repair finishes within your tombstone grace period to prevent deleted data from resurrecting.

<div align="center">
  <img src="diagrams/read_repair_anti_entropy.svg" width="1200" />
</div>
