# Cache, Servers, and Reference Numbers

<!--
Covers:
- Memory for cache (the 80/20 rule)
- Number of servers needed
- Powers of two, data size units
- Latency numbers: L1/L2 cache, RAM, SSD, HDD, network within a datacenter vs across regions
-->

## Memory for Cache (the 80/20 Rule)

### How It Works

In many read-heavy systems, roughly `80%` of requests hit `~20%` of the dataset (hot keys and items). Caching that hot subset delivers major latency and database offload gains without needing to cache everything.

$$\text{Cache Memory} \approx \text{Hot Dataset Size} \times (1 + \text{Overhead Factor})$$

- **Hot Dataset Size:** Based on daily or active read footprint (such as `20%` of daily reads or the active working set over a time window).
- **Overhead Factor:** Extra headroom (`~20%–30%`) for keys, metadata, pointers, serialization, eviction buffers, and fragmentation.
- **Rule of thumb:** Treat `80/20` as a starting heuristic, not a guarantee → skewed traffic (celebrity or flash items) can raise hit rates with less memory, while long-tail queries need larger caches or shorter TTLs.

### Example Sizing

| Step | Formula | Example (`500 GB` daily read working set, `20%` hot set, `25%` overhead) |
| :--- | :--- | :--- |
| **Hot Working Set** | `500 GB * 20%` | `100 GB` |
| **With Overhead (`+25%`)** | `100 GB * 1.25` | `125 GB` |
| **Cluster Provisioning** | Size with `~20%–30%` free headroom plus replicas | `~150–160 GB` usable per replica set |

- **Watch-outs:** Pair cache sizing with an **eviction policy** (such as `LRU` or `LFU`), a **TTL**, and **cache-warming or stampede protection** so cold starts or hot keys do not overwhelm origin databases.

<div align="center">
  <img src="diagrams/cache_memory_80_20.svg" width="1200" />
</div>

<br>

---

## Number of Servers Needed

### How It Works

Size compute instances by dividing **peak workload** by **safe single-server capacity**, then add headroom and redundancy:

$$\text{Servers Needed} = \left\lceil \frac{\text{Peak Load}}{\text{Safe Capacity per Server} \times \text{Target Utilization}} \right\rceil + \text{Redundancy}$$

- **Bottleneck-first sizing:** A single server can be bounded by **CPU/QPS**, **memory (RAM)**, **network bandwidth**, or **disk/connection limits** → calculate per bottleneck and take the **maximum** required count.
- **Target utilization (`~60%–75%`):** Never run stateless or worker fleets at `100%` average utilization → keep headroom for traffic spikes, garbage collection, rolling deploys, and node loss.

### Example Calculation

| Bottleneck Factor | Formula | Example (`10,000` Peak QPS, `1,500` safe QPS/server @ `70%` target) |
| :--- | :--- | :--- |
| **Effective QPS / Server** | `1,500 * 0.70` | `1,050 QPS / server` |
| **Base Server Count** | `Peak QPS / Effective QPS / Server` | `10,000 / 1,050` $\approx$ `9.5` → `10` servers |
| **With `N+1` / AZ Buffer** | Add failover or AZ headroom (`+2` servers) | `12` servers (spread across Availability Zones) |

<div align="center">
  <img src="diagrams/number_of_servers.svg" width="1200" />
</div>

<br>

---

## Powers of Two and Data Size Units

### Powers of Two Cheat Sheet

| Power | Exact Value | Approximate Decimal | Common HLD Meaning |
| :--- | :--- | :--- | :--- |
| $2^{10}$ | `1,024` | $\approx 10^3$ (`1 thousand`) | `1 KiB` (`~1 KB`) |
| $2^{20}$ | `1,048,576` | $\approx 10^6$ (`1 million`) | `1 MiB` (`~1 MB`) |
| $2^{30}$ | `1,073,741,824` | $\approx 10^9$ (`1 billion`) | `1 GiB` (`~1 GB`) |
| $2^{40}$ | `1,099,511,627,776` | $\approx 10^{12}$ (`1 trillion`) | `1 TiB` (`~1 TB`) |
| $2^{50}$ | `1,125,899,906,842,624` | $\approx 10^{15}$ (`1 quadrillion`) | `1 PiB` (`~1 PB`) |

### Unit Conventions

- **Binary (`KiB`, `MiB`, `GiB`) vs. Decimal (`KB`, `MB`, `GB`):** RAM and OS or storage internals align with powers of two (`1024`), while storage vendors, cloud billing, and quick HLD math often use decimal steps ($10^3$). The gap grows to `~10%` at `TB` and `~12.6%` at `PB` → either is fine for napkin math as long as you state your convention.
- **Bits vs. Bytes:** `1 Byte = 8 bits` → `100 MB/s` $\approx$ `800 Mbps` (`~0.8 Gbps`).

<div align="center">
  <img src="diagrams/powers_of_two_data_units.svg" width="1200" />
</div>

<br>

---

## Latency Numbers

### Time Unit Conversion

`1 s` = `1,000 ms` (milliseconds) = `1,000,000 µs` (microseconds) = `1,000,000,000 ns` (nanoseconds)

### Order-of-Magnitude Reference Table

| Operation / Layer | Typical Latency | Relative Scale / HLD Takeaway |
| :--- | :--- | :--- |
| **L1 cache reference** | `~0.5–1 ns` | Fastest CPU-local access for in-process hot loops |
| **L2 cache reference** | `~4–7 ns` | `~5x–10x` slower than L1, still sub-10 ns |
| **Main memory (RAM) reference** | `~100 ns` | `~100x` slower than L1, in-memory or cache tier speed |
| **SSD random / sequential read** | `~20–150 µs` (4K) / `~1 ms` (1 MB) | `~1,000x+` slower than RAM for random access, strong DB and index storage |
| **HDD seek / read** | `~5–10 ms` seek / `~20–30 ms` (1 MB) | Much slower random I/O → avoid random HDD seeks on hot paths, suit cold or sequential scans |
| **Network round trip (same datacenter)** | `~0.5 ms` (`500 µs`) | `~2,000` round trips/sec max ceiling if strictly serial → batch or parallelize calls |
| **Network round trip (cross-region / intercontinental)** | `~40–200+ ms` (such as `~150 ms` cross-continent) | Speed-of-light and routing floor → keep user-facing critical paths local or regional, replicate async |

### Design Implications

- **Cache hierarchy matters:** Avoiding even a single disk or DB read or cross-AZ or cross-region hop can cut latency by orders of magnitude.
- **Serial hops compound:** Five sequential `50 ms` network calls add `~250 ms` → fan out independent calls in parallel and keep synchronous chains short.

<div align="center">
  <img src="diagrams/latency_numbers.svg" width="1200" />
</div>
