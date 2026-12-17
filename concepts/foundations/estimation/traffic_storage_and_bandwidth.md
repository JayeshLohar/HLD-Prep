# Traffic, storage and bandwidth

<!--
Covers:
- DAU / MAU → QPS, peak QPS
- Storage per day/year, with replication factor
- Bandwidth (ingress / egress)
-->

## DAU / MAU → QPS, peak QPS

- **DAU & MAU:** Daily Active Users and Monthly Active Users → establishes active user base and stickiness (`DAU / MAU` ratio).
- **Average QPS (Queries Per Second):**
  $$\text{Seconds per day} = 24 \times 60 \times 60 = 86,400 \text{ s} \quad (\approx 10^5 \text{ s for quick back-of-the-envelope math})$$
  $$\text{Average QPS} = \frac{\text{DAU} \times \text{Actions per user per day}}{86,400}$$
  - Separate **Read QPS** and **Write QPS** when read/write ratios differ sharply.
- **Peak QPS:** Real traffic is uneven across hours, time zones, campaigns, or flash events → apply a peak multiplier (`2x` to `5x+` average QPS depending on workload).
  $$\text{Peak QPS} = \text{Average QPS} \times \text{Peak Multiplier}$$
- **Quick Mental Shortcut:** `100,000` writes/day $\approx$ `~1.16` writes/sec average (`~3–5` writes/sec peak); `86.4M` requests/day $\approx$ `1,000` QPS average.

| Metric / Step | Formula / Rule of Thumb | Example (`10M` DAU, `5` reads + `0.5` writes / user / day, `3x` peak) |
| :--- | :--- | :--- |
| **Avg Read QPS** | `(DAU * Reads/day) / 86,400` | `(10M * 5) / 86,400` $\approx$ `~579 QPS` |
| **Peak Read QPS** | `Avg Read QPS * Peak Factor` | `579 * 3` $\approx$ `~1,736 QPS` |
| **Avg Write QPS** | `(DAU * Writes/day) / 86,400` | `(10M * 0.5) / 86,400` $\approx$ `~58 QPS` |
| **Peak Write QPS** | `Avg Write QPS * Peak Factor` | `58 * 3` $\approx$ `~174 QPS` |

> **Interview tip:** State assumptions openly (e.g., `86,400 s/day` vs `10^5 s/day`, peak factor `3x`) and round cleanly so arithmetic stays fast and error-free.

<div align="center">
  <img src="diagrams/dau_mau_qps.svg" width="1000" />
</div>

<br>

---

## Storage per day/year, with replication factor

- **Raw Storage per Day:**
  $$\text{Raw Storage / Day} = \text{Daily Writes} \times \text{Average Record / Payload Size}$$
  - Remember to include metadata, indexes, tombstones/versions, or overhead when relevant (`~10%–30%` extra depending on engine).
- **Storage over Time (with Replication & Growth Headroom):**
  $$\text{Storage / Year} = \text{Raw Storage / Day} \times 365 \times \text{Replication Factor}$$
  - **Replication Factor (`RF`):** Number of copies kept for durability and availability (e.g., `RF = 3` across availability zones or replicas).
  - Always check **usable capacity** vs. **raw disk capacity** plus headroom (`20%–30%` free space for compaction, rebalancing, and growth).
- **Unit Cheat Sheet:**
  - `1 KB` = `10^3` bytes, `1 MB` = `10^6` bytes, `1 GB` = `10^9` bytes, `1 TB` = `10^12` bytes, `1 PB` = `10^15` bytes (decimal SI approximation often used in HLD estimates).

| Step | Formula | Example (`1M` new items/day, `2 KB`/item, `RF = 3`) |
| :--- | :--- | :--- |
| **Raw / Day** | `1,000,000 * 2 KB` | `2,000,000 KB` = `2 GB / day` |
| **Raw / Year** | `2 GB/day * 365 days` | `730 GB / year` (`~0.73 TB/yr`) |
| **Replicated / Year (`RF=3`)** | `Raw / Year * 3` | `2,190 GB / year` (`~2.19 TB/yr`) |
| **5-Year Raw + `RF=3`** | `Replicated / Year * 5` | `~10.95 TB` (before index/compaction overhead) |

<div align="center">
  <img src="diagrams/storage_estimation.svg" width="1000" />
</div>

<br>

---

## Bandwidth (ingress / egress)

- **Ingress Bandwidth:** Rate of incoming data arriving at your system (writes, uploads, event ingestion).
  $$\text{Ingress} \approx \text{Write QPS} \times \text{Average Write Payload Size}$$
- **Egress Bandwidth:** Rate of outgoing data sent from your system to clients/consumers (reads, downloads, media/feed responses).
  $$\text{Egress} \approx \text{Read QPS} \times \text{Average Read Payload Size}$$
  - Egress is often **much larger** than ingress in read-heavy or media/content systems (fan-out reads, large responses, CDN cache misses vs. hits).
- **Converting Bytes/sec to Bits/sec (`bps`):**
  $$1 \text{ Byte} = 8 \text{ bits} \implies \text{Bandwidth (bps)} = \text{Throughput (Bytes/s)} \times 8$$
  - Network links are commonly quoted in `Mbps` or `Gbps`, whereas payload sizes are quoted in `KB` or `MB`.

| Direction | Formula | Example (`1,000` Read QPS @ `10 KB`, `100` Write QPS @ `2 KB`) |
| :--- | :--- | :--- |
| **Ingress (Bytes/s)** | `Write QPS * Avg Write Size` | `100 * 2 KB` = `200 KB/s` (`~0.2 MB/s`) |
| **Ingress (bits/s)** | `Ingress Bytes/s * 8` | `200 KB/s * 8` = `1,600 Kb/s` (`~1.6 Mbps`) |
| **Egress (Bytes/s)** | `Read QPS * Avg Read Size` | `1,000 * 10 KB` = `10,000 KB/s` = `10 MB/s` |
| **Egress (bits/s)** | `Egress Bytes/s * 8` | `10 MB/s * 8` = `80 Mbps` |

- **HLD Checkpoints:** Separate **origin bandwidth** (hit by cache misses/dynamic APIs) from **CDN/edge bandwidth**, and verify peak egress against NIC, NAT gateway, or load balancer limits.

<div align="center">
  <img src="diagrams/bandwidth_ingress_egress.svg" width="1000" />
</div>