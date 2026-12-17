# Requirements and scaling

<!--
Covers:
- Functional vs non-functional requirements
- Scalability: vertical (scale up) vs horizontal (scale out)
- Latency vs throughput, bandwidth
- Performance vs scalability
-->

## Functional vs non-functional requirements

- **Functional Requirements (FRs):** Define **what the system does** → core user journeys, business workflows, inputs, and expected outputs (e.g., *"Users can shorten a URL and redirect to the original destination"*).
  - Keep FRs focused on APIs and domain behavior; avoid prescribing databases, caches, or queues prematurely.
- **Non-Functional Requirements (NFRs):** Define **how well the system operates** under real-world load and failure conditions.
  - **Availability & Reliability:** Uptime SLAs (e.g., `99.9%` vs. `99.99%`), fault tolerance, automatic failover, and idempotency/retries.
  - **Latency & Throughput:** Tail latency budgets (`p95`, `p99`) and expected read/write QPS or events/sec.
  - **Consistency & Durability:** Strong vs. eventual consistency per endpoint, plus RPO (Recovery Point Objective) and RTO (Recovery Time Objective).
  - **Scalability & Cost Efficiency:** Traffic/storage growth headroom (e.g., `10x–100x`), multi-region readiness, and infrastructure cost bounds.
  - **Security & Compliance:** AuthN/AuthZ, encryption in transit/at rest, rate limiting, and audit trails.

| Dimension | Functional Requirements | Non-Functional Requirements |
| :--- | :--- | :--- |
| **Core Question** | *What features must exist?* | *How fast, reliable, safe, and scalable must it be?* |
| **Driven By** | Product specs & user workflows | Traffic volume, SLAs, failure tolerance, business risk |
| **Examples** | Search catalog, place order, send alert | `p99 < 150 ms`, `99.99%` availability, zero data loss |
| **HLD Impact** | Endpoints, domain models, core data flows | Caching, replication, sharding, async queues, load balancing |

> **Interview tip:** Tie NFRs to specific endpoints. Read paths often accept eventual consistency for low latency, whereas financial or inventory mutations usually require stronger consistency and idempotency.

<div align="center">
  <img src="diagrams/funtional_vs_non_functional_requirements.svg" width="1000" />
</div>

<br>

---

## Scalability

**Scalability** is a system's ability to handle growing load (requests/sec, concurrent users, or data volume) by adding resources while keeping performance within SLA bounds.

### Vertical Scaling (Scale Up) vs. Horizontal Scaling (Scale Out)

| Dimension | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
| :--- | :--- | :--- |
| **Mechanism** | Upgrade a single node with more CPU, RAM, or faster NVMe storage. | Add more commodity nodes behind a load balancer. |
| **Complexity** | Low → no distributed coordination or code changes needed. | High → requires load balancing, service discovery, and handling partial failures. |
| **Ceiling** | Bounded by largest available hardware specs. | Virtually unbounded capacity growth. |
| **Availability** | Single point of failure (SPOF) unless paired with failover replicas. | High resilience → individual node failures are absorbed by remaining nodes. |
| **Cost Curve** | Diminishing returns; high-end hardware scales non-linearly in price. | Linear, elastic scaling (pay for capacity added/removed via autoscaling). |

### Key Architectural Enablers for Horizontal Scaling
- **Stateless Compute:** Externalize session/user state into Redis, a database, or signed tokens so any app instance can serve any request.
- **Database Read Replicas:** Offload read-heavy traffic from the primary node (account for replication lag).
- **Partitioning / Sharding:** Split data across nodes via a shard key (e.g., `tenant_id`, `user_id`) to scale write throughput and storage; guard against hot keys.
- **Caching & CDNs:** Serve hot reads from in-memory stores (Redis/Memcached) or edge caches to protect storage layers.
- **Asynchronous Decoupling:** Use queues/logs (Kafka, SQS) to absorb traffic bursts and decouple slow downstream consumers.

<div align="center">
  <img src="diagrams/vertical_vs_horizontal_scaling.svg" width="1000" />
</div>

<br>

---

## Latency vs throughput, bandwidth

- **Latency:** The time taken for a single operation or request to travel from client to server and back (measured in `ms` or `µs`).
  - Always evaluate **tail latency (`p95`, `p99`)** rather than averages → tail spikes dominate user experience and amplify across fan-out microservice calls.
- **Throughput:** The rate at which useful operations or data are processed over time (e.g., `requests/sec`, `writes/sec`, `MB/s`).
- **Bandwidth:** The maximum theoretical or sustained data transfer capacity of a network link or interface over time (e.g., `10 Gbps`).

### How They Interact & Bottleneck
- **Bandwidth vs. Throughput:** Bandwidth is the *width of the pipe*; throughput is *how much useful work actually flows through it*. High bandwidth does not guarantee high request throughput if requests suffer from lock contention, heavy serialization overhead, or slow downstream round trips.
- **Latency vs. Throughput (Little's Law):**
  $$L = \lambda \times W$$
  Where $L$ = average concurrency (in-flight requests), $\lambda$ = throughput (arrival rate), and $W$ = average latency. If worker concurrency $L$ is fixed, higher latency $W$ directly caps achievable throughput $\lambda$. Conversely, pushing throughput near saturation causes queues to build and latency to spike non-linearly.
- **Common Bottlenecks:**
  - Sequential network hops / N+1 database queries / missing indexes
  - Connection pool exhaustion, lock contention, or GC pauses
  - Oversized payloads saturating network I/O or serialization CPU

<div align="center">
  <img src="diagrams/latency_throughput_bandwidth.svg" width="1000" />
</div>


<br>

---

## Performance vs scalability

- **Performance:** How **fast and resource-efficient** a system is for a given workload on a fixed hardware baseline (e.g., dropping `p99` latency from `350 ms` to `60 ms`, or reducing CPU per request).
- **Scalability:** How effectively a system **maintains performance and grows capacity** as load increases and resources are added (e.g., handling `10x` traffic by scaling from 5 to 50 nodes without SLA degradation).

### Key Distinctions & Trade-Offs
- **Fast $\neq$ Scalable:** A single-node in-memory engine can deliver sub-millisecond latency at low traffic, yet collapse once dataset size or write concurrency exceeds one machine's limits.
- **Scalable $\neq$ Fast:** Introducing sharding, distributed consensus, or extra network hops allows horizontal capacity growth while *increasing* single-request latency due to network overhead or scatter-gather queries.
- **HLD Rule of Thumb:**
  1. Optimize single-node **performance** first (indexing, batching, connection pooling, avoiding unnecessary hops).
  2. Design the topology for **scalability** (stateless tiers, partitioned data, async pipelines) so growth does not force a rewrite.

<div align="center">
  <img src="diagrams/performance_vs_scalability.svg" width="1000" />
</div>