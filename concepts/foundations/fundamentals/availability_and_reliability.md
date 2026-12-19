# Availability and Reliability

<!--
Covers:
- Availability, reliability, durability, fault tolerance (and how they differ)
- Nines of availability, uptime math, availability of components in series vs parallel
- SLA / SLO / SLI, error budgets
- Single point of failure (SPOF), redundancy
-->

## Availability, Reliability, Durability, and Fault Tolerance

### Definitions and Differences

- **Availability:** Proportion of time a system is operational and able to serve valid requests when needed → usually shown as a percentage (`99.9%`, `99.99%`).
- **Reliability:** Probability that a system operates without failure over a **specified time period** under stated conditions (such as running for 30 days without a crash or data corruption).
  - **Watch-out:** A service can have high overall availability yet low reliability if it flaps or restarts often and recovers fast.
- **Durability:** Likelihood that stored data is **not lost, corrupted, or silently altered** over time (such as `99.999999999%` or 11 nines for object storage).
- **Fault Tolerance:** Ability of a system to **continue operating without interruption or degraded core service** even when one or more components fail.

### Comparison

| Concept | Core Question | Primary Metric / Target | Typical HLD Mechanism |
| :--- | :--- | :--- | :--- |
| **Availability** | Is the system up and responding now? | Uptime `%` (`99.9%`–`99.999%`) | Health checks, load balancers, multi-AZ failover |
| **Reliability** | Does it keep working cleanly over a time window? | MTBF (Mean Time Between Failures), failure rate | Bug-free rollouts, retries, circuit breakers, stability |
| **Durability** | Will written data still exist intact later? | Data loss `%` over a year (11 nines) | Multi-copy replication, erasure coding, backups, WAL |
| **Fault Tolerance** | Does it survive component failures smoothly? | Zero or minimal impact during failures | Redundant nodes, quorum writes, graceful degradation |

- **Rule of thumb:** Separate *being reachable* (availability) from *not losing data* (durability) and *surviving failures without dropping user requests* (fault tolerance).

<div align="center">
  <img src="diagrams/availability_reliability_durability.svg" width="1200" />
</div>

<br>

---

## Nines of Availability, Uptime Math, and Series vs. Parallel Components

### Nines and Allowed Downtime

Calculate allowed downtime from availability and a total time window:

$$\text{Allowed Downtime} = (1 - \text{Availability}) \times \text{Total Time}$$

Reference table based on a 365-day year (`525,600` minutes) and a 30-day month (`43,200` minutes):

| Availability | Allowed Downtime / Year | Allowed Downtime / Month (30d) | Allowed Downtime / Week |
| :--- | :--- | :--- | :--- |
| **99%** (2 nines) | `~3.65 days` (`87.6 hrs`) | `~7.2 hrs` | `~1.68 hrs` |
| **99.9%** (3 nines) | `~8.76 hrs` (`525.6 min`) | `~43.2 min` | `~10.1 min` |
| **99.95%** | `~4.38 hrs` (`262.8 min`) | `~21.6 min` | `~5.0 min` |
| **99.99%** (4 nines) | `~52.6 min` | `~4.32 min` | `~1.01 min` |
| **99.999%** (5 nines) | `~5.26 min` | `~25.9 sec` | `~6.05 sec` |

### Components in Series vs. Parallel

- **Series (All must work → failure of any breaks the path):**

$$A_{\text{series}} = A_1 \times A_2 \times \dots \times A_n$$

  - **Example:** A request passes API Gateway (`0.999`) → Auth Service (`0.999`) → Database (`0.999`). Combined availability is `0.999 * 0.999 * 0.999 = 0.997002999` (`~99.7%`), lower than any single component.
  - **Rule of thumb:** More hops in the critical path → lower end-to-end availability.
- **Parallel / Active-Active Redundancy (At least one must work → fails only if all fail):**

$$A_{\text{parallel}} = 1 - (1 - A_1)(1 - A_2)\dots(1 - A_n)$$

  - **Example:** Two independent replicas each at `0.99` (`1%` failure chance). Combined availability is `1 - (0.01 * 0.01) = 0.9999` (`99.99%`).
  - **Watch-outs:** Watch for **correlated failures** (shared power, same AZ, bad deploy, or shared DB) → breaks the independence assumption.

<div align="center">
  <img src="diagrams/nines_of_availability.svg" width="1200" />
</div>

<br>

---

## SLA, SLO, SLI, and Error Budgets

### Definitions

- **SLI (Service Level Indicator):** A **measured quantitative metric** of service health from the user's perspective.
  - **Examples:** Ratio of `HTTP 2xx` responses to total requests, or fraction of requests completing with latency under `200 ms`.
- **SLO (Service Level Objective):** A **target value or range** for an SLI over a rolling window (an internal reliability goal).
  - **Example:** `99.95%` of valid read requests succeed with `p99` under `200 ms` over a rolling `28-day` window.
- **SLA (Service Level Agreement):** A **contractual or external promise** to customers with consequences (such as service credits or refunds) if breached.
  - **Rule of thumb:** Keep the SLA **looser than the SLO** → gives engineering room to catch issues before an SLA violation happens.

### Error Budgets

The error budget is the **allowed amount of unreliability** permitted by the SLO over a window:

$$\text{Error Budget} = 1 - \text{SLO}$$

- **Example:** If the SLO is `99.9%` over `30 days` (`43,200` minutes), the error budget is `0.1%` = `43.2 minutes` of allowed downtime or bad requests.
- **How it works:**
  - Healthy budget → ship features and experiments faster.
  - Nearly or fully exhausted budget → freeze risky launches and prioritize reliability fixes, observability, and toil reduction.

<div align="center">
  <img src="diagrams/sla_slo_sli_error_budgets.svg" width="1200" />
</div>

<br>

---

## Single Point of Failure (SPOF) and Redundancy

### Single Point of Failure (SPOF)

An SPOF is any component, link, or dependency whose failure **brings down the whole system or a core workflow** because there is no working backup or alternative path.

- **Examples:** Single DB primary with no failover, single NAT gateway or load balancer, hardcoded single AZ, or a shared config or auth service without fallback.

### Redundancy Models

Redundancy duplicates critical components or paths so a backup can take over when one fails.

- **Active-Passive (Hot/Warm Standby):** Primary handles traffic while standby takes over on failover.
  - **Watch-outs:** Failover delay, split-brain, or stale standby state.
- **Active-Active:** Multiple nodes or instances serve traffic concurrently → better utilization and faster cutover.
  - **Watch-outs:** Needs load distribution and state or conflict handling.
- **N+1 Redundancy:** Provision `N` units needed for peak load plus `1` extra unit → losing one unit still meets capacity.

### Caveats and Best Practices

- **Watch-out:** Redundancy alone does not guarantee high availability → you also need **automated health checks, fast failover, isolation from shared or correlated faults, and load testing** to verify failover does not overload surviving nodes.

<div align="center">
  <img src="diagrams/spof_redundancy.svg" width="1200" />
</div>
