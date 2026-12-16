# Availability and reliability

<!--
Covers:
- Availability, reliability, durability, fault tolerance (and how they differ)
- Nines of availability, uptime math, availability of components in series vs parallel
- SLA / SLO / SLI, error budgets
- Single point of failure (SPOF), redundancy
-->

## Availability, reliability, durability, fault tolerance (and how they differ)

- **Availability:** Proportion of time a system is operational and able to serve valid requests when needed -> usually expressed as a percentage (`99.9%`, `99.99%`).
- **Reliability:** Probability that a system operates without failure over a **specified time period** under stated conditions (e.g., *"runs for 30 days without a crash or data corruption"*).
  - A service can have high availability overall yet low reliability if it flaps/restarts frequently and recovers fast.
- **Durability:** Likelihood that stored data is **not lost, corrupted, or silently altered** over time (e.g., `99.999999999%` / 11 nines for object storage).
- **Fault Tolerance:** Ability of a system to **continue operating without interruption or degraded core service** even when one or more components fail.

| Concept | Core Question | Primary Metric / Target | Typical HLD Mechanism |
| :--- | :--- | :--- | :--- |
| **Availability** | *Is the system up and responding now?* | Uptime `%` (`99.9%`–`99.999%`) | Health checks, load balancers, multi-AZ failover |
| **Reliability** | *Does it keep working cleanly over a time window?* | MTBF (`Mean Time Between Failures`), failure rate | Bug-free rollouts, retries, circuit breakers, stability |
| **Durability** | *Will written data still exist intact later?* | Data loss `%` over a year (`11 nines`) | Multi-copy replication, erasure coding, backups, WAL |
| **Fault Tolerance** | *Does it survive component failures smoothly?* | Zero/minimal impact during failures | Redundant nodes, quorum writes, graceful degradation |

> **Interview tip:** Separate *being reachable* (availability) from *not losing data* (durability) and *surviving failures without dropping user requests* (fault tolerance).

<div align="center">
  <img src="diagrams/availability-reliability-durability.svg" width="800" />
</div>

<br>

---

## Nines of availability, uptime math, availability of components in series vs parallel

### Nines & Allowed Downtime
- **Formula:**
  $$\text{Allowed Downtime} = (1 - \text{Availability}) \times \text{Total Time}$$
- **Common Reference Table (365-day year = `525,600` min; 30-day month = `43,200` min):**

| Availability | Allowed Downtime / Year | Allowed Downtime / Month (30d) | Allowed Downtime / Week |
| :--- | :--- | :--- | :--- |
| **99%** (2 nines) | `~3.65 days` (`87.6 hrs`) | `~7.2 hrs` | `~1.68 hrs` |
| **99.9%** (3 nines) | `~8.76 hrs` (`525.6 min`) | `~43.2 min` | `~10.1 min` |
| **99.95%** | `~4.38 hrs` (`262.8 min`) | `~21.6 min` | `~5.0 min` |
| **99.99%** (4 nines) | `~52.6 min` | `~4.32 min` | `~1.01 min` |
| **99.999%** (5 nines) | `~5.26 min` | `~25.9 sec` | `~6.05 sec` |

### Components in Series vs. Parallel
- **Series (All must work -> failure of any breaks the path):**
  $$A_{\text{series}} = A_1 \times A_2 \times \dots \times A_n$$
  - Example: Request passes API Gateway (`0.999`) -> Auth Service (`0.999`) -> Database (`0.999`).
  - Combined availability = `0.999 * 0.999 * 0.999 = 0.997002999` (`~99.7%`, lower than any single component).
  - More hops in the critical path -> lower end-to-end availability.
- **Parallel / Active-Active Redundancy (At least one must work -> fails only if all fail):**
  $$A_{\text{parallel}} = 1 - (1 - A_1)(1 - A_2)\dots(1 - A_n)$$
  - Example: Two independent replicas each at `0.99` (`1%` failure chance).
  - Combined availability = `1 - (0.01 * 0.01) = 0.9999` (`99.99%`).
  - Watch out for **correlated failures** (shared power, same AZ, bad deploy, or shared DB) -> breaks independence assumption.

<div align="center">
  <img src="diagrams/nines-of-availability.svg" width="800" />
</div>

<br>

---

## SLA / SLO / SLI, error budgets

- **SLI (Service Level Indicator):** A **measured quantitative metric** of service health from the user's perspective.
  - Examples: ratio of `HTTP 2xx` responses to total requests, or fraction of requests completing with latency `< 200 ms`.
- **SLO (Service Level Objective):** A **target value or range** for an SLI over a rolling window (internal reliability goal).
  - Example: `99.95%` of valid read requests succeed with `p99 < 200 ms` over a rolling `28-day` window.
- **SLA (Service Level Agreement):** A **contractual / external promise** to customers with consequences (e.g., service credits or refunds) if breached.
  - Usually **looser than the SLO** -> gives engineering room to catch issues before an SLA violation occurs.
- **Error Budget:** The **allowed amount of unreliability** permitted by the SLO over a window.
  $$\text{Error Budget} = 1 - \text{SLO}$$
  - Example: If SLO is `99.9%` over `30 days` (`43,200` min), error budget is `0.1%` = `43.2 minutes` of allowed downtime/bad requests.
  - **How teams use it:**
    - Budget healthy -> ship features and experiments faster.
    - Budget nearly/fully exhausted -> freeze risky launches, prioritize reliability fixes, observability, and toil reduction.

<div align="center">
  <img src="diagrams/sla-slo-sli-error-budgets.svg" width="800" />
</div>

<br>

---

## Single point of failure (SPOF), redundancy

- **Single Point of Failure (SPOF):** Any component, link, or dependency whose failure **brings down the whole system or a core workflow** because there is no working backup or alternative path.
  - Common SPOFs: single DB primary with no failover, single NAT gateway/load balancer, hardcoded single AZ, or a shared config/auth service without fallback.
- **Redundancy:** Duplicating critical components or paths so a backup can take over if one fails.
  - **Active-Passive (Hot/Warm Standby):** Primary handles traffic; standby takes over on failover (watch out for failover delay, split-brain, or stale standby state).
  - **Active-Active:** Multiple nodes/instances serve traffic concurrently -> better utilization and faster cutover, though needs load distribution and state/conflict handling.
  - **N+1 Redundancy:** Provision `N` units needed for peak load plus `1` extra unit so losing one still meets capacity.
- **Important Caveat:** Redundancy alone does not guarantee high availability -> you also need **automated health checks, fast failover, isolation from shared/correlated faults, and load testing** to verify failover does not overload surviving nodes.

<div align="center">
  <img src="diagrams/spof-redundancy.svg" width="800" />
</div>