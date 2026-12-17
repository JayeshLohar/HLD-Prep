# TCP, UDP and ports

<!--
Covers:
- TCP: 3-way handshake, 4-way termination, flow control, congestion control, retransmission
- UDP and when to use it
- Ports and sockets
-->

## TCP

- **Connection-Oriented & Reliable Byte Stream:** Establishes a stateful connection, guarantees ordered and lossless delivery via sequence numbers and ACKs, and handles framing at the application layer (`HTTP`, `gRPC`, `PostgreSQL`, `Redis`, `Kafka`).
- **3-Way Handshake (Connection Setup):**
  1. Client sends `SYN` with initial sequence number `x`.
  2. Server replies `SYN-ACK` (`ACK = x + 1`, server `SYN` with sequence number `y`).
  3. Client sends `ACK` (`ACK = y + 1`) → connection enters `ESTABLISHED` (data can piggyback on step 3).
  - *HLD / scale implication:* High short-lived connection churn increases handshake latency (`+1 RTT` before first data byte) and can pressure server `SYN` backlog or ephemeral ports → use **keep-alive** and **connection pooling**.
- **4-Way Termination (Connection Teardown):**
  1. Initiator sends `FIN` (no more data to send from this side).
  2. Peer replies `ACK` (`FIN_WAIT_2` / `CLOSE_WAIT` transition).
  3. Peer sends its own `FIN` when done sending.
  4. Initiator replies `ACK` → enters `TIME_WAIT` (typically `2 * MSL` so stray packets from the closed connection do not collide with future connections).
  - *HLD implication:* High churn of short client/proxy connections can accumulate `TIME_WAIT` sockets → prefer persistent connections or connection pools between services.
- **Flow Control (Receiver Protection):**
  - Prevents a fast sender from overwhelming a slow receiver's buffer using the **advertised receive window (`rwnd`)** in TCP headers.
  - If `rwnd = 0`, the sender pauses data transmission and sends periodic window probes until buffer space frees up.
- **Congestion Control (Network Protection):**
  - Prevents a sender from flooding congested network links or intermediate buffers using a **congestion window (`cwnd`)** → effective send window is `min(cwnd, rwnd)`.
  - Key phases: **Slow Start** (exponential `cwnd` growth per RTT), **Congestion Avoidance** (linear growth), and **Fast Retransmit / Fast Recovery** on duplicate ACKs or timeouts.
  - *HLD implication:* Packet loss on lossy or congested links shrinks `cwnd`, causing throughput drops and latency spikes even when server CPU is idle.
- **Retransmission:**
  - Unacknowledged segments trigger retransmission either via **Retransmission Timeout (`RTO`)** (exponential backoff on repeated loss) or **Fast Retransmit** (3 duplicate ACKs indicate packet loss before timer expiry).
  - *HLD implication:* Retries at the TCP layer can add tens to hundreds of milliseconds of tail latency → combine with application-level timeouts, circuit breakers, and **idempotency** on higher-level retries.

<div align="center">
  <img src="diagrams/tcp.svg" width="1000" />
</div>

<br>

---

## UDP and when to use it

- **Connectionless & Unreliable Datagram Protocol:** Sends discrete packets (`datagrams`) without handshakes, ordering guarantees, delivery acknowledgments, or built-in congestion control.
  - *Advantages:* Lower connection overhead (`0 RTT` setup), predictable low latency, no head-of-line blocking across lost packets, and support for multicast/broadcast.
  - *Trade-off:* Application code (or a protocol built on top like `QUIC`) must handle packet loss, reordering, duplicate filtering, or rate/congestion control if needed.
- **When to Use UDP in HLD:**
  - **Real-time audio/video & VoIP:** Late packets are stale → dropping or interpolating beats waiting for retransmissions (`RTP` over `UDP`, `WebRTC`).
  - **Multiplayer gaming & telemetry/metrics/IoT:** Fresh state/samples matter more than every historical packet (`1%` dropped telemetry/position packet is often acceptable).
  - **Low-overhead request/response or edge transport:** **DNS** (typically small queries over `UDP`), service discovery/health probes, and **QUIC / HTTP/3** (runs over `UDP` to avoid TCP head-of-line blocking and speed up connection establishment).

<div align="center">
  <img src="diagrams/udp.svg" width="1000" />
</div>

<br>

---

## Ports and sockets

- **Ports (`16-bit`, `0–65535`):** Logical endpoints on a host that multiplex traffic to specific processes/services:
  - **Well-known / System ports (`0–1023`):** Standard protocols (`80` HTTP, `443` HTTPS, `22` SSH, `53` DNS).
  - **Registered ports (`1024–49151`):** Common app/datastore defaults (`5432` PostgreSQL, `6379` Redis, `9092` Kafka).
  - **Ephemeral / Dynamic ports (`49152–65535` or OS-configured range):** Short-lived client ports assigned for outbound connections.
- **Sockets:** An abstraction representing one end of a network communication channel, uniquely identified in TCP/IP by a **5-tuple**:
  $$\text{(Protocol, Source IP, Source Port, Destination IP, Destination Port)}$$
  - A listening server socket binds `(Protocol, Local IP, Service Port)` and spawns/accepts connections distinguished by client `(Source IP, Source Port)`.
- **HLD Bottlenecks to Watch:**
  - **Ephemeral port exhaustion:** Opening too many outbound connections from a single client/NAT IP to the same `(Dest IP, Dest Port)` can exhaust available source ports → reuse connections via pooling/keep-alive or add more client/NAT IPs.
  - **File descriptor / connection limits:** Each open socket consumes OS file descriptors and kernel memory → tune `ulimit`/kernel limits and cap pool sizes to protect downstream services.

<div align="center">
  <img src="diagrams/ports_sockets.svg" width="1000" />
</div>