# Load Balancer

<!--
Covers:
- Load balancer placement: client side vs server side
- L4 (transport) vs L7 (application) load balancing
- Algorithms: round robin, weighted round robin, least connections, least response time, IP hash, random, resource-based
- Health checks: active vs passive
- Sticky sessions (session affinity)
- Load balancer redundancy: active-passive, active-active, floating IP
- DNS load balancing vs hardware vs software load balancers (Nginx, HAProxy, Envoy, AWS ALB/NLB)
- Global server load balancing (GSLB)
-->

## Definition

A **load balancer** is a traffic director that sits in front of multiple servers and spreads incoming requests across healthy ones → keeps any single server from getting overwhelmed, lowers latency, and prevents outages when a node dies.

- **Best for:** Scaling horizontally, hiding server pools behind one entry point, and surviving node failures.
- **Watch-outs:** Still needs redundancy of its own so the load balancer itself does not become a single point of failure.

<div align="center">
  <img src="diagrams/load_balancer.svg" width="1200" />
</div>

<br>

---

## Load Balancer Placement

### Client-Side Load Balancing

The client keeps its own list of backend instances (from a service registry or DNS) and picks one locally before sending a request.

- **How it works:** The client checks service discovery, tracks healthy addresses, and runs a local pick rule (like round robin, least connections, or zone-aware routing).
- **Best for:** Saving a hop for lower latency and letting clients pick nearby or preferred zones.
- **Watch-outs:** You need discovery and routing logic inside client libraries or sidecars across every language and team.

### Server-Side Load Balancing

Clients talk to a single load balancer or proxy tier, which finds healthy backends and forwards the traffic.

- **How it works:** Clients connect to one VIP or endpoint while the load balancer runs health checks and spreads requests across healthy instances.
- **Best for:** Keeping clients simple and centralizing TLS, routing, metrics, retries, auth, and rate limits.
- **Watch-outs:** Adds an extra network hop, so the load balancer tier needs redundancy to avoid becoming a bottleneck or single point of failure.

<div align="center">
  <img src="diagrams/load_balancer_placement.svg" width="1200" />
</div>

<br>

---

## L4 (Transport) vs. L7 (Application) Load Balancing

### L4 Load Balancing (Transport Layer, TCP/UDP)

Routes traffic using network and transport details (source or destination IP, port, protocol) without reading the payload.

- **How it works:** Forwards or NATs packets and connections (or passes encrypted TLS straight through) based on flow state.
- **Best for:** Raw TCP or UDP services, huge connection counts, and TLS passthrough with very low overhead.
- **Watch-outs:** Cannot route by URL path, headers, or cookies, and cannot split HTTP/2 streams across separate backends on one connection.

### L7 Load Balancing (Application Layer, HTTP/HTTPS/gRPC)

Routes traffic after reading or terminating application details like paths, hosts, headers, cookies, and gRPC routes.

- **How it works:** Accepts client connections (often ending TLS there), inspects each request, applies routing rules, and forwards over pooled or separate upstream connections.
- **Best for:** Web, REST, GraphQL, or gRPC APIs, path or host routing, canary splits, HTTP/2 per-request balancing, and shared HTTP rules.
- **Watch-outs:** Uses more CPU and memory per request than L4 → often sits behind an L4 layer.

### L4 vs. L7 Comparison

| Dimension | L4 Load Balancing | L7 Load Balancing |
| :--- | :--- | :--- |
| **Inspection Level** | IP, TCP or UDP ports, transport state | HTTP or gRPC paths, headers, cookies, metadata |
| **Connection Handling** | Forwards or NATs connections or streams | Terminates client traffic and pools upstream connections |
| **Routing Granularity** | Connection or flow level | Per request (even inside HTTP/2 streams) |
| **Typical Fit** | Raw TCP or UDP, high throughput, TLS passthrough | Path or host routing, canary splits, HTTP or gRPC rules |

<div align="center">
  <img src="diagrams/l4_l7_load_balancing.svg" width="1200" />
</div>

<br>

---

## Algorithms

- **Round Robin:** Cycles through healthy servers in order (`1 → 2 → 3 → 1...`).
  - **How it works:** Moves a pointer around the pool and hands one request to each server in turn.
  - **Best for:** Matching hardware and fairly even request times.
  - **Watch-outs:** Can overload a server if some requests are heavy or connections stay open for ages.
- **Weighted Round Robin:** Gives bigger or stronger servers higher numbers so they take more turns.
  - **How it works:** Higher-weight nodes get more slots per cycle (like `3:1`, sending about three requests to A for every one to B).
  - **Best for:** Mixed instance sizes or gradual canary rollouts.
  - **Watch-outs:** Static weights do not react automatically if a server slows down at runtime.
- **Least Connections:** Sends each new request to the server with the fewest open connections right now.
  - **How it works:** Tracks active connection counts per node and picks the lowest → often combined with weights.
  - **Best for:** Uneven request lengths or long-lived connections.
  - **Watch-outs:** A single connection can still burn tons of CPU even if counts look low.
- **Least Response Time:** Favors the server with the fastest recent replies, usually alongside active connection counts.
  - **How it works:** Watches recent response or probe latency and steers traffic toward quicker, lighter nodes.
  - **Best for:** Dodging slow or degraded servers fast.
  - **Watch-outs:** Needs smoothing or decay so a brief blip or cold cache does not starve or flood a node.
- **IP Hash:** Hashes the client IP (or key) with modulo math so repeat calls usually hit the same server.
  - **How it works:** Uses `hash(key) % N` to pick a node → when a server drops, `N` shrinks and almost everything reshuffles (like `52 % 10 = 2` turning into `52 % 9 = 7`, losing warm caches).
  - **Best for:** Simple stickiness or small pools where cache misses are cheap.
  - **Watch-outs:** Big NAT gateways or carrier IP shifts can bunch traffic up, and scaling or failovers trigger wide reshuffles.
- **Consistent Hashing:** Maps both nodes and keys onto a shared hash ring so pool changes only move a small slice of traffic.
  - **How it works:** Each key walks clockwise to the next healthy node on the ring → if one node drops, only its keys move to the next neighbor while others keep their warm caches.
  - **Best for:** Distributed caches, sharded stores, and stateful routing where node changes happen often.
  - **Watch-outs:** Needs virtual nodes to keep the ring balanced, and the receiving neighbor can still take a load spike.
- **Random (and Power of Two Choices):** Picks a server at random, or samples two at random and picks the better one (**Power of Two Choices**).
  - **How it works:** Pure random needs zero coordination. Power of Two Choices checks two healthy nodes and picks whichever has fewer active connections or less load.
  - **Best for:** High scale with minimal overhead → Power of Two Choices cuts hot spots way better than blind random.
  - **Watch-outs:** Pure random can still leave hot spots on skewed traffic.
- **Resource-Based:** Picks servers using live health and resource signals instead of just weights or connection counts.
  - **How it works:** Reads metrics like CPU, memory, queue depth, or load headers to steer away from busy nodes.
  - **Best for:** Messy workloads and noisy neighbors.
  - **Watch-outs:** Adds telemetry overhead and needs damping or cooldowns so traffic does not bounce back and forth.

<div align="center">
  <img src="diagrams/load_balancer_algorithms.svg" width="1200" />
</div>

<br>

---

## Health Checks

### Active Health Checks

The load balancer sends periodic probes (like `GET /healthz`, a TCP check, or gRPC health) to every backend.

- **How it works:** After a set number of passes or failures within a timeout and interval, it marks the node healthy or unhealthy and pauses traffic until recovery.
- **Best for:** Catching crashed or frozen servers early.
- **Watch-outs:** A shallow `/healthz` misses dead DBs or queues, while heavy checks on every probe can hammer shared systems if too frequent.

### Passive Health Checks (Outlier Detection)

Watches real user traffic (like `5xx` errors, timeouts, or resets) instead of sending extra probes.

- **How it works:** If a node crosses an error threshold over a window, the load balancer temporarily kicks it out and lets traffic back in slowly.
- **Best for:** Catching real-world overload or bad queries that synthetic probes miss.
- **Watch-outs:** Poorly tuned thresholds can eject too many nodes during a short spike.

<div align="center">
  <img src="diagrams/health_checks.svg" width="1200" />
</div>

<br>

---

## Sticky Sessions (Session Affinity)

Keeps requests from the same client or session pointed at the same backend for a set window.

- **How it works:** Tracks the client via a cookie, header, token, or IP hash → routes follow-up calls to that same instance.
- **Best for:** Apps with local in-memory session state, warm local caches, or pinned connections.
- **Watch-outs:** Can cause **load skew** (heavy users or shared NATs piling onto one node) and **failover drops** if that node dies or scales down.
- **Rule of thumb:** Keep backends stateless and store sessions in Redis or a database when you can.

<div align="center">
  <img src="diagrams/sticky_sessions.svg" width="1200" />
</div>

<br>

---

## Load Balancer Redundancy

- **Active-Passive:** One main load balancer takes all the traffic while a backup sits ready and steps in if the main one dies.
  - **How it works:** Heartbeats or protocols like VRRP notice when the primary drops and promote the backup.
  - **Best for:** Simpler state and easier failover behavior.
  - **Watch-outs:** Backup hardware sits idle most of the time, and switching over can briefly drop open connections.
- **Active-Active:** Several load balancer nodes handle live traffic together at the same time.
  - **How it works:** Uses Anycast, ECMP, DNS, or shared VIPs to split traffic and pulls dead nodes out of the mix.
  - **Best for:** Better hardware usage, higher total throughput, and handling traffic spikes more smoothly.
  - **Watch-outs:** Harder routing, state sync, and monitoring.
- **Floating IP (VIP):** A single Virtual IP that stays the same for clients while shifting between load balancer nodes under the hood.
  - **How it works:** Relies on **VRRP** or **BGP / ECMP** → clients keep using the same entry IP even after a failover.
  - **Best for:** Keeping client entry points steady when nodes fail.
  - **Watch-outs:** Test failover speed, ARP or BGP settle times, and split-brain edge cases thoroughly.

<div align="center">
  <img src="diagrams/load_balancer_redundancy.svg" width="1200" />
</div>

<br>

---

## DNS Load Balancing vs. Hardware vs. Software Load Balancers (Nginx, HAProxy, Envoy, AWS ALB/NLB)

### DNS Load Balancing

Spreads traffic by returning multiple `A` or `AAAA` records (or rotating order or geo answers via round-robin DNS or GeoDNS).

- **How it works:** Resolvers and clients get target IPs and connect directly without a central proxy hop.
- **Best for:** Low cost and simple global or multi-region steering.
- **Watch-outs:** **DNS caching (TTL)** slows failover, health checks are coarse, and HTTP paths or headers cannot be inspected.

### Hardware Load Balancers

Dedicated physical boxes (like F5 or Citrix NetScaler) built for heavy traffic management.

- **How it works:** Purpose-built appliances terminate or forward traffic and enforce TLS and security rules in on-prem data centers.
- **Best for:** Steady high throughput and hardware acceleration in data centers.
- **Watch-outs:** Steep upfront or license costs, less elasticity, and slower setup.

### Software and Cloud Load Balancers

Run on VMs, containers, or managed cloud infrastructure to balance L4 or L7 traffic.

- **How it works:** Software proxies run on your compute nodes, while managed cloud balancers handle scaling and multi-AZ failover for you.
- **Best for:** Flexibility, lower cost, and fast automation.
- **Watch-outs:** Self-managed software still needs tuning, upgrades, and capacity planning.
- **Nginx:** Popular HTTP reverse proxy and L7 or L4 balancer with strong static serving and flexible routing (open-source core plus commercial features).
- **HAProxy:** Fast TCP or HTTP (L4 or L7) balancer known for low latency, fine connection controls, and built-in metrics.
- **Envoy:** Cloud-native L4 or L7 proxy common in microservices, service meshes, and gateways, with dynamic xDS config, rich telemetry, and strong HTTP/2 and gRPC support.
- **AWS ALB (Application Load Balancer):** Managed cloud **L7** balancer (HTTP, HTTPS, gRPC) with path or host routing, target groups, WebSockets, and WAF or Cognito hooks.
- **AWS NLB (Network Load Balancer):** Managed cloud **L4** balancer (TCP, UDP, TLS) built for high throughput, low latency, static or zonal IPs, and huge connection counts.

<div align="center">
  <img src="diagrams/dns_vs_hardware_vs_software_load_balancers.svg" width="1200" />
</div>

<br>

---

## Global Server Load Balancing (GSLB)

Spreads traffic across separate data centers, cloud regions, or providers rather than just one zone or cluster.

- **How it works:** Pairs DNS steering (like GeoDNS, latency routing, or health-aware answers) with regional probes and sometimes Anycast to pick a site.
- **Routing factors:** Looks at client location or measured latency, site health, capacity weights, and data residency rules.
- **Best for:** Global users, multi-region active-active setups, and disaster recovery.
- **Watch-outs:** DNS caching (TTL) can delay cutover in outages, and multi-region writes make cross-region data sync and consistency harder.

<div align="center">
  <img src="diagrams/global_server_load_balancing.svg" width="1200" />
</div>
