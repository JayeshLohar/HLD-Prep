# HLD Acronyms and Abbreviations

<!--
Covers:
- Networking & Edge
- Cloud & Reliability
- Compute, Scaling & Concurrency
- Databases, Storage & Data Systems
- Distributed Systems & Resilience Patterns
-->

## Networking & Edge

- **NAT (Network Address Translation):** Maps private IP addresses (e.g., inside a VPC) to a public IP address -> commonly used so private subnets can make outbound internet calls without exposing direct public IPs.
- **VPC (Virtual Private Cloud):** Isolated virtual network environment in the cloud where you define subnets, route tables, security groups, and gateways.
- **CIDR (Classless Inter-Domain Routing):** IP address block notation (e.g., `10.0.0.0/16`) used to size VPCs and subnets.
- **DNS (Domain Name System):** Translates human-readable domain names into IP addresses and routes traffic via records (`A`, `AAAA`, `CNAME`, `TXT`).
- **CDN (Content Delivery Network):** Geographically distributed edge servers that cache static assets, media, or cacheable API responses closer to users -> lowers latency and origin load.
- **LB (Load Balancer):** Distributes incoming traffic across multiple backend targets (`L4` transport/TCP/UDP vs. `L7` HTTP/gRPC/path-based routing).
- **API GW (API Gateway):** Entry point for client APIs that handles routing, authN/authZ, rate limiting, request/response transformation, and protocol translation.
- **TLS / mTLS (Transport Layer Security / Mutual TLS):** Encrypts traffic in transit (`TLS`); `mTLS` requires both client and server to present valid certificates for strong service-to-service identity.
- **RPC / gRPC / REST:** Communication protocols/styles -> `REST` (resource-oriented HTTP/JSON), `RPC` (remote procedure call), `gRPC` (high-performance HTTP/2 RPC using Protocol Buffers).


<br>

---

## Cloud & Reliability

- **AZ (Availability Zone):** One or more physically isolated data centers within a cloud region with independent power, cooling, and networking -> designed to survive localized facility/power faults.
- **SPOF (Single Point of Failure):** Any component or path whose failure takes down the system or a critical flow because no redundant backup or failover exists.
- **HA (High Availability):** System design that minimizes downtime and keeps services accessible despite component failures (often measured in "nines" like `99.9%` or `99.99%`).
- **DR (Disaster Recovery):** Procedures and infrastructure to restore operations after a severe outage or region-level incident.
- **RPO (Recovery Point Objective):** Maximum acceptable **data loss** measured in time (e.g., `RPO = 5 min` -> you can afford at most 5 minutes of lost recent writes).
- **RTO (Recovery Time Objective):** Maximum acceptable **downtime** to restore service after an incident (e.g., `RTO = 15 min` -> service must be back within 15 minutes).
- **SLI / SLO / SLA:**
  - **SLI (Service Level Indicator):** Measured reliability indicator (e.g., success rate or `p99` latency).
  - **SLO (Service Level Objective):** Internal target for an SLI over a window (e.g., `99.95%` success over 30 days).
  - **SLA (Service Level Agreement):** External contract/commitment with consequences if breached.
- **MTBF / MTTR:** `MTBF` (Mean Time Between Failures) measures reliability/stability; `MTTR` (Mean Time To Recovery) measures how fast a system recovers from failure.


<br>

---

## Compute, Scaling & Concurrency

- **QPS / RPS / TPS:** Queries Per Second / Requests Per Second / Transactions Per Second -> measures workload throughput.
- **DAU / MAU:** Daily Active Users / Monthly Active Users -> used with `DAU/MAU` stickiness to estimate traffic and scale.
- **p50 / p95 / p99:** Percentile latencies -> `p99` means 99% of requests are faster than this value and 1% are slower (tail latency).
- **HPA / VPA:** Horizontal Pod Autoscaler (adds/removes replicas) / Vertical Pod Autoscaler (adjusts CPU/memory requests/limits), commonly seen in Kubernetes.
- **IOPS (Input/Output Operations Per Second):** Number of read/write storage operations per second -> critical for database and disk sizing.
- **GC (Garbage Collection):** Automatic memory reclamation in managed runtimes (e.g., JVM, Go) -> long GC pauses can cause tail-latency spikes.


<br>

---

## Databases, Storage & Data Systems

- **ACID:** Atomicity, Consistency, Isolation, Durability -> properties of reliable relational/transactional database operations.
- **BASE:** Basically Available, Soft state, Eventual consistency -> common characterization of distributed/eventually consistent data stores.
- **CAP / PACELC:**
  - **CAP:** Under a network **P**artition, choose between **A**vailability and **C**onsistency.
  - **PACELC:** If there is a **P**artition, choose **A** vs **C**; **E**lse (normal operation), trade **L**atency vs **C**onsistency.
- **WAL (Write-Ahead Log):** Append-only log written before data pages/state are updated -> ensures durability and crash recovery.
- **LSM / B-Tree:** Common storage indexing structures -> `LSM` (Log-Structured Merge-tree) favors high write throughput with sequential appends/compaction; `B-Tree` favors balanced point/range reads and in-place updates.
- **CDC (Change Data Capture):** Captures row/log changes from a database stream (often via WAL/binlog) and publishes them to downstream consumers, caches, search indexes, or warehouses.
- **ELT / ETL:** Extract, Load, Transform / Extract, Transform, Load -> data integration patterns for moving and shaping analytical/operational data.
- **OLTP / OLAP:**
  - **OLTP (Online Transaction Processing):** Low-latency, high-concurrency point reads/writes for live application state.
  - **OLAP (Online Analytical Processing):** High-volume aggregations, scans, and analytical queries across large historical datasets.
- **S3 / Blob / Object Storage:** Scalable, durable key-value object storage for files, backups, media, and open table data (e.g., Parquet/Iceberg/Delta).


<br>

---

## Distributed Systems & Resilience Patterns

- **LRU / LFU:** Cache eviction policies -> `LRU` (Least Recently Used) evicts oldest-accessed items; `LFU` (Least Frequently Used) evicts lowest-frequency items.
- **TTL (Time To Live):** Expiration duration on cached entries, messages, DNS records, or database rows.
- **CQRS (Command Query Responsibility Segregation):** Separates write/command models from read/query models so each can be scaled and tuned independently.
- **EDA (Event-Driven Architecture):** Components communicate asynchronously by producing and consuming domain/system events over a broker or log.
- **DLQ (Dead-Letter Queue):** Queue where messages that fail processing repeatedly (after retries) are routed for inspection, alerting, or replay without blocking healthy traffic.
- **2PC / Saga:** Distributed transaction patterns -> `2PC` (Two-Phase Commit) uses coordinator locks/votes (stronger atomicity, blocking/coordinator risk); `Saga` breaks a workflow into local transactions with compensating actions for failures.
- **Paxos / Raft:** Consensus algorithms used so a cluster of nodes agrees on logs, state transitions, or leader election despite node failures.
- **RBAC / IAM / JWT:** `RBAC` (Role-Based Access Control), `IAM` (Identity and Access Management), `JWT` (JSON Web Token) for stateless claims/auth.