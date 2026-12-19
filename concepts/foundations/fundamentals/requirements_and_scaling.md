# Requirements and Scaling

<!--
Covers:
- Functional vs non-functional requirements
- Scalability: vertical (scale up) vs horizontal (scale out)
- Latency vs throughput, bandwidth
- Performance vs scalability
-->

## Functional vs. Non-Functional Requirements

### Definitions

- **Functional Requirements (FRs):** Define **what the system does** → core user journeys, business workflows, inputs, and expected outputs (such as users shortening a URL and redirecting to the original destination).
  - **Rule of thumb:** Keep FRs focused on APIs and domain behavior. Avoid prescribing databases, caches, or queues too early.
- **Non-Functional Requirements (NFRs):** Define **how well the system operates** under real-world load and failure conditions.
  - **Availability and reliability:** Uptime SLAs (such as `99.9%` vs. `99.99%`), fault tolerance, automatic failover, and idempotency or retries.
  - **Latency and throughput:** Tail latency budgets (`p95`, `p99`) and expected read or write QPS or events per second.
  - **Consistency and durability:** Strong versus eventual consistency per endpoint, plus RPO (Recovery Point Objective) and RTO (Recovery Time Objective).
  - **Scalability and cost efficiency:** Traffic or storage growth headroom (such as `10x–100x`), multi-region readiness, and infrastructure cost bounds.
  - **Security and compliance:** AuthN and AuthZ, encryption in transit and at rest, rate limiting, and audit trails.

### Comparison

| Dimension | Functional Requirements | Non-Functional Requirements |
| :--- | :--- | :--- |
| **Core Question** | What features must exist? | How fast, reliable, safe, and scalable must it be? |
| **Driven By** | Product specs and user workflows | Traffic volume, SLAs, failure tolerance, business risk |
| **Examples** | Search catalog, place order, send alert | `p99` under `150 ms`, `99.99%` availability, zero data loss |
| **HLD Impact** | Endpoints, domain models, core data flows | Caching, replication, sharding, async queues, load balancing |

- **Rule of thumb:** Tie NFRs to specific endpoints. Read paths often accept eventual consistency for low latency, while financial or inventory mutations usually require stronger consistency and idempotency.

<div align="center">
  <img src="diagrams/funtional_vs_non_functional_requirements.svg" width="1200" />
</div>

<br>

---

## Scalability

### How It Works

**Scalability** is a system's ability to handle growing load (requests per second, concurrent users, or data volume) by adding resources while keeping performance within SLA bounds.

### Vertical Scaling (Scale Up) vs. Horizontal Scaling (Scale Out)

| Dimension | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
| :--- | :--- | :--- |
| **Mechanism** | Upgrade a single node with more CPU, RAM, or faster NVMe storage. | Add more commodity nodes behind a load balancer. |
| **Complexity** | Low → no distributed coordination or code changes needed. | High → requires load balancing, service discovery, and handling partial failures. |
| **Ceiling** | Bounded by largest available hardware specs. | Virtually unbounded capacity growth. |
| **Availability** | Single point of failure (SPOF) unless paired with failover replicas. | High resilience → individual node failures are absorbed by remaining nodes. |
| **Cost Curve** | Diminishing returns. High-end hardware scales non-linearly in price. | Linear, elastic scaling (pay for capacity added or removed via autoscaling). |

### Key Enablers for Horizontal Scaling

- **Stateless compute:** Move session or user state into Redis, a database, or signed tokens → any app instance can serve any request.
- **Database read replicas:** Offload read-heavy traffic from the primary node.
  - **Watch-out:** Account for replication lag.
- **Partitioning and sharding:** Split data across nodes via a shard key (such as `tenant_id` or `user_id`) to scale write throughput and storage.
  - **Watch-out:** Guard against hot keys.
- **Caching and CDNs:** Serve hot reads from in-memory stores (such as Redis or Memcached) or edge caches to protect storage layers.
- **Asynchronous decoupling:** Use queues or logs (such as Kafka or SQS) to absorb traffic bursts and decouple slow downstream consumers.

<div align="center">
  <img src="diagrams/vertical_vs_horizontal_scaling.svg" width="1200" />
</div>

<br>

---

## Latency vs. Throughput and Bandwidth

### Core Concepts

- **Latency:** Time taken for a single operation or request to travel from client to server and back (measured in `ms` or `µs`).
  - **Rule of thumb:** Always evaluate **tail latency (`p95`, `p99`)** rather than averages → tail spikes dominate user experience and amplify across fan-out microservice calls.
- **Throughput:** Rate at which useful operations or data are processed over time (such as `requests/sec`, `writes/sec`, or `MB/s`).
- **Bandwidth:** Maximum theoretical or sustained data transfer capacity of a network link or interface over time (such as `10 Gbps`).

### How They Interact and Bottleneck

- **Bandwidth vs. throughput:** Bandwidth is the width of the pipe. Throughput is how much useful work actually flows through it. High bandwidth does not guarantee high request throughput if requests hit lock contention, heavy serialization overhead, or slow downstream round trips.
- **Latency vs. throughput (Little's Law):**

$$L = \lambda \times W$$

  - Here $L$ is average concurrency (in-flight requests), $\lambda$ is throughput (arrival rate), and $W$ is average latency.
  - If worker concurrency $L$ is fixed, higher latency $W$ directly caps achievable throughput $\lambda$. Conversely, pushing throughput near saturation causes queues to build and latency to spike non-linearly.
- **Watch-outs (common bottlenecks):**
  - Sequential network hops, N+1 database queries, or missing indexes.
  - Connection pool exhaustion, lock contention, or garbage collection pauses.
  - Oversized payloads saturating network I/O or serialization CPU.

<div align="center">
  <img src="diagrams/latency_throughput_bandwidth.svg" width="1200" />
</div>

<br>

---

## Performance vs. Scalability

### Definitions

- **Performance:** How **fast and resource-efficient** a system is for a given workload on a fixed hardware baseline (such as dropping `p99` latency from `350 ms` to `60 ms`, or lowering CPU per request).
- **Scalability:** How effectively a system **maintains performance and grows capacity** as load increases and resources are added (such as handling `10x` traffic by scaling from 5 to 50 nodes without SLA degradation).

### Key Trade-Offs and Rule of Thumb

- **Fast does not equal scalable:** A single-node in-memory engine can deliver sub-millisecond latency at low traffic, yet collapse once dataset size or write concurrency exceeds one machine's limits.
- **Scalable does not equal fast:** Sharding, distributed consensus, or extra network hops can enable horizontal capacity growth while increasing single-request latency due to network overhead or scatter-gather queries.
- **Rule of thumb:**
  1. Optimize single-node **performance** first (indexing, batching, connection pooling, avoiding unnecessary hops).
  2. Design the topology for **scalability** (stateless tiers, partitioned data, async pipelines) → growth does not force a rewrite.

<div align="center">
  <img src="diagrams/performance_vs_scalability.svg" width="1200" />
</div>
