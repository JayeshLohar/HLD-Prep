# System traits and trade-offs

<!--
Covers:
- Stateless vs stateful services
- Read-heavy vs write-heavy systems
- Trade-off thinking: consistency vs availability, latency vs consistency, cost vs performance
-->

## Stateless vs stateful services

- **Stateless Services:** Do **not** store client session or conversational/transaction state in local memory or local disk between requests -> every request carries enough context (e.g., JWT, request ID, or fetches state from an external store).
  - *HLD advantages:* Easy horizontal autoscaling, fast rolling deploys, simple load balancing, and instant replacement of crashed nodes.
  - *Trade-off:* Externalizing state to Redis or a database adds a network hop and shifts state complexity to the data layer.
- **Stateful Services:** Retain **persistent or session-bound state** across requests (e.g., databases, caches, Kafka/message brokers, WebSocket connection hubs, or leader-elected schedulers).
  - *HLD advantages:* Low-latency local access to hot state, ordered/partitioned processing, or persistent connection routing.
  - *Trade-off:* Harder to scale and rebalance (requires shard/partition movement, replication, consensus, and careful draining during restarts).

| Dimension | Stateless Services | Stateful Services |
| :--- | :--- | :--- |
| **State Location** | External store (Redis, DB) or client/token | Local disk, memory, or cluster-managed state |
| **Scaling & Failover** | Add/remove instances freely behind LB | Rebalancing partitions, leader election, warmup needed |
| **Typical Examples** | API gateways, REST/gRPC compute workers, auth filters | PostgreSQL, Redis, Kafka, stateful stream/worker nodes |

> **Interview tip:** Push state down into dedicated stateful stores (DBs, caches, queues) so your compute/API tier stays stateless wherever possible.

<div align="center">
  <img src="diagrams/stateless_vs_stateful.svg" width="800" />
</div>

<br>

---

## Read-heavy vs write-heavy systems

- **Read-Heavy Systems:** Significantly higher read QPS than write QPS (often `10:1` to `100:1+`, e.g., product catalogs, feeds, URL redirects, reference lookups).
  - *Primary bottlenecks:* Database read IOPS, hot keys, and tail latency on frequent queries.
  - *Common HLD choices:* Multi-tier caching (CDN, Redis/Memcached), read replicas, denormalized/precomputed read views, and pagination.
- **Write-Heavy Systems:** High ingest or mutation rate (high write QPS, large event streams, or frequent state updates, e.g., telemetry/metrics ingestion, clickstream/audit logs, high-frequency order/pricing updates).
  - *Primary bottlenecks:* Disk write throughput, lock/index contention, WAL/compaction overhead, and downstream consumer lag.
  - *Common HLD choices:* Append-only logs/event queues (Kafka, SQS) to buffer bursts, LSM-tree/columnar or partitioned stores, batched/incremental writes, and async processing.

| Trait | Read-Heavy Workload | Write-Heavy Workload |
| :--- | :--- | :--- |
| **Dominant Pressure** | Query volume, hot keys, read tail latency | Write concurrency, storage I/O, queue/compaction lag |
| **Typical Optimizations** | Caching, read replicas, precomputation, CDN | Partitioning/sharding, async buffers, batching, append logs |
| **Watch-Outs** | Cache stampedes, stale data / replication lag | Shard hot-spots, backpressure, out-of-order/duplicate events |

<div align="center">
  <img src="diagrams/read_vs_write_heavy.svg" width="800" />
</div>

<br>

---

## Trade-off thinking

Strong HLD answers explicitly state **what you gain, what you give up, and under what failure or load condition**.

### Consistency vs. Availability (PACELC / CAP Lens)
- **Consistency vs. Availability (under network partitions):** When a partition splits nodes, you choose between rejecting/blocking some operations to avoid stale/conflicting reads (**CP**), or serving available replicas even if responses may be stale or require conflict resolution (**AP**).
  - *Example:* Account balance or seat reservation -> lean toward stronger consistency/locking; social feed or product view count -> often tolerate eventual consistency.
- **Latency vs. Consistency:** Enforcing linearizable/strong consistency often requires synchronous replication, distributed locks, or quorum reads/writes across nodes -> adds network round-trip latency. Relaxing to eventual consistency or reading from a local/cached replica lowers latency.
- **Cost vs. Performance:** Lowering `p99` latency or increasing throughput usually raises spend (bigger/more instances, provisioned IOPS, low-latency caches, multi-AZ/multi-region replication).
  - *HLD approach:* Match tiering to business impact -> spend on hot paths and critical SLAs, use cheaper storage/compute or batch/async paths for cold data and non-critical background work.

| Trade-Off Pair | Optimizing First Option Gives | Cost / Risk of First Option | Optimizing Second Option Gives | Cost / Risk of Second Option |
| :--- | :--- | :--- | :--- | :--- |
| **Consistency vs. Availability** | Predictable, non-conflicting state | Unavailable/errors during partitions | High uptime & responsiveness | Stale reads, write conflicts, merge logic |
| **Latency vs. Consistency** | Fresh/coordinated reads & writes | Extra round trips, lock/quorum wait | Fast responses, higher read scale | Eventual staleness, race-condition care |
| **Cost vs. Performance** | Fast `p99`, high headroom, low lag | Higher compute, memory, & network bill | Lower infra spend & unit cost | Slower tail latency, tighter capacity limits |

<div align="center">
  <img src="diagrams/trade_off_thinking.svg" width="800" />
</div>