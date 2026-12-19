# System Traits and Trade-Offs

<!--
Covers:
- Stateless vs stateful services
- Read-heavy vs write-heavy systems
- Trade-off thinking: consistency vs availability, latency vs consistency, cost vs performance
-->

## Stateless vs. Stateful Services

### Definitions and Trade-Offs

- **Stateless Services:** Do **not** store client session or conversational or transaction state in local memory or local disk between requests → every request carries enough context (such as a JWT or request ID) or fetches state from an external store.
  - **Pros:** Easy horizontal autoscaling, fast rolling deploys, simple load balancing, and instant replacement of crashed nodes.
  - **Key trade-offs:** Moving state to Redis or a database adds a network hop and shifts state complexity to the data layer.
- **Stateful Services:** Retain **persistent or session-bound state** across requests (such as databases, caches, Kafka or message brokers, WebSocket connection hubs, or leader-elected schedulers).
  - **Pros:** Low-latency local access to hot state, ordered or partitioned processing, or persistent connection routing.
  - **Key trade-offs:** Harder to scale and rebalance → requires shard or partition movement, replication, consensus, and careful draining during restarts.

### Comparison

| Dimension | Stateless Services | Stateful Services |
| :--- | :--- | :--- |
| **State Location** | External store (Redis, DB) or client/token | Local disk, memory, or cluster-managed state |
| **Scaling & Failover** | Add or remove instances freely behind LB | Rebalancing partitions, leader election, warmup needed |
| **Typical Examples** | API gateways, REST/gRPC compute workers, auth filters | PostgreSQL, Redis, Kafka, stateful stream/worker nodes |

- **Rule of thumb:** Push state down into dedicated stateful stores (databases, caches, queues) → keep the compute or API tier stateless wherever possible.

<div align="center">
  <img src="diagrams/stateless_vs_stateful.svg" width="1200" />
</div>

<br>

---

## Read-Heavy vs. Write-Heavy Systems

### Workload Profiles

- **Read-Heavy Systems:** Much higher read QPS than write QPS (often `10:1` to `100:1+`, such as product catalogs, feeds, URL redirects, or reference lookups).
  - **Watch-outs (primary bottlenecks):** Database read IOPS, hot keys, and tail latency on frequent queries.
  - **Common choices:** Multi-tier caching (CDN, Redis or Memcached), read replicas, denormalized or precomputed read views, and pagination.
- **Write-Heavy Systems:** High ingest or mutation rate (high write QPS, large event streams, or frequent state updates, such as telemetry or metrics ingestion, clickstream or audit logs, or high-frequency order or pricing updates).
  - **Watch-outs (primary bottlenecks):** Disk write throughput, lock or index contention, WAL or compaction overhead, and downstream consumer lag.
  - **Common choices:** Append-only logs or event queues (such as Kafka or SQS) to buffer bursts, LSM-tree or columnar or partitioned stores, batched or incremental writes, and async processing.

### Comparison

| Trait | Read-Heavy Workload | Write-Heavy Workload |
| :--- | :--- | :--- |
| **Dominant Pressure** | Query volume, hot keys, read tail latency | Write concurrency, storage I/O, queue or compaction lag |
| **Typical Optimizations** | Caching, read replicas, precomputation, CDN | Partitioning or sharding, async buffers, batching, append logs |
| **Watch-Outs** | Cache stampedes, stale data or replication lag | Shard hot-spots, backpressure, out-of-order or duplicate events |

<div align="center">
  <img src="diagrams/read_vs_write_heavy.svg" width="1200" />
</div>

<br>

---

## Trade-Off Thinking

Strong system design answers explicitly state **what you gain, what you give up, and under what failure or load condition**.

### Core Trade-Offs

- **Consistency vs. Availability (PACELC / CAP lens):** When a network partition splits nodes, you choose between rejecting or blocking some operations to avoid stale or conflicting reads (**CP**), or serving available replicas even if responses may be stale or require conflict resolution (**AP**).
  - **Example:** Account balances or seat reservations lean toward stronger consistency or locking. Social feeds or product view counts often tolerate eventual consistency.
- **Latency vs. Consistency:** Enforcing linearizable or strong consistency often requires synchronous replication, distributed locks, or quorum reads or writes across nodes → adds network round-trip latency. Relaxing to eventual consistency or reading from a local or cached replica lowers latency.
- **Cost vs. Performance:** Lowering `p99` latency or raising throughput usually increases spend (larger or more instances, provisioned IOPS, low-latency caches, multi-AZ or multi-region replication).
  - **Rule of thumb:** Match tiering to business impact → spend on hot paths and critical SLAs, and use cheaper storage or compute or batch or async paths for cold data and non-critical background work.

### Trade-Off Matrix

| Trade-Off Pair | Optimizing First Option Gives | Cost / Risk of First Option | Optimizing Second Option Gives | Cost / Risk of Second Option |
| :--- | :--- | :--- | :--- | :--- |
| **Consistency vs. Availability** | Predictable, non-conflicting state | Unavailable or errors during partitions | High uptime and responsiveness | Stale reads, write conflicts, merge logic |
| **Latency vs. Consistency** | Fresh or coordinated reads and writes | Extra round trips, lock or quorum wait | Fast responses, higher read scale | Eventual staleness, race-condition care |
| **Cost vs. Performance** | Fast `p99`, high headroom, low lag | Higher compute, memory, and network bill | Lower infra spend and unit cost | Slower tail latency, tighter capacity limits |

<div align="center">
  <img src="diagrams/trade_off_thinking.svg" width="1200" />
</div>
