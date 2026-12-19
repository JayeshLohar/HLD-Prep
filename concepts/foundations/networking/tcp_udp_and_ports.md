# TCP, UDP, and Ports

<!--
Covers:
- TCP: 3-way handshake, 4-way termination, flow control, congestion control, retransmission
- UDP and when to use it
- Ports and sockets
-->

## TCP

### How It Works

TCP is a **connection-oriented and reliable byte stream** protocol. It establishes a stateful connection, guarantees ordered and lossless delivery through sequence numbers and ACKs, and leaves message framing to the application layer (`HTTP`, `gRPC`, `PostgreSQL`, `Redis`, `Kafka`).

### 3-Way Handshake (Connection Setup)

1. The client sends a `SYN` with initial sequence number `x`.
2. The server replies with `SYN-ACK` (`ACK = x + 1`, server `SYN` with sequence number `y`).
3. The client sends an `ACK` (`ACK = y + 1`) → connection enters `ESTABLISHED` (data can piggyback on step 3).

- **Watch-outs:** High short-lived connection churn raises handshake latency (`+1 RTT` before the first data byte) and can pressure the server `SYN` backlog or ephemeral ports → use **keep-alive** and **connection pooling**.

### 4-Way Termination (Connection Teardown)

1. The initiator sends a `FIN` (no more data to send from this side).
2. The peer replies with an `ACK` (`FIN_WAIT_2` or `CLOSE_WAIT` transition).
3. The peer sends its own `FIN` when done sending.
4. The initiator replies with an `ACK` → enters `TIME_WAIT` (typically `2 * MSL` so stray packets from the closed connection do not collide with future connections).

- **Watch-outs:** High churn of short client or proxy connections can build up `TIME_WAIT` sockets → prefer persistent connections or connection pools between services.

### Flow Control (Receiver Protection)

- **How it works:** Prevents a fast sender from overwhelming a slow receiver's buffer using the **advertised receive window (`rwnd`)** in TCP headers.
- **Zero window:** If `rwnd = 0`, the sender pauses data transmission and sends periodic window probes until buffer space frees up.

### Congestion Control (Network Protection)

- **How it works:** Prevents a sender from flooding congested network links or intermediate buffers using a **congestion window (`cwnd`)** → effective send window is `min(cwnd, rwnd)`.
- **Key phases:** **Slow Start** (exponential `cwnd` growth per RTT), **Congestion Avoidance** (linear growth), and **Fast Retransmit or Fast Recovery** on duplicate ACKs or timeouts.
- **Watch-outs:** Packet loss on lossy or congested links shrinks `cwnd` → causes throughput drops and latency spikes even when server CPU is idle.

### Retransmission

- **How it works:** Unacknowledged segments trigger retransmission either via **Retransmission Timeout (`RTO`)** (exponential backoff on repeated loss) or **Fast Retransmit** (3 duplicate ACKs indicate packet loss before timer expiry).
- **Watch-outs:** TCP-layer retries can add tens to hundreds of milliseconds of tail latency → pair with application-level timeouts, circuit breakers, and **idempotency** on higher-level retries.

<div align="center">
  <img src="diagrams/tcp.svg" width="1200" />
</div>

<br>

---

## UDP and When to Use It

### How It Works

UDP is a **connectionless and unreliable datagram protocol**. It sends discrete packets (`datagrams`) without handshakes, ordering guarantees, delivery acknowledgments, or built-in congestion control.

- **Pros:** Lower connection overhead (`0 RTT` setup), predictable low latency, no head-of-line blocking across lost packets, and support for multicast or broadcast.
- **Key trade-offs:** Application code (or a protocol built on top like `QUIC`) must handle packet loss, reordering, duplicate filtering, or rate and congestion control if needed.

### When to Use UDP

- **Real-time audio, video, and VoIP:** Late packets are stale → dropping or interpolating beats waiting for retransmissions (`RTP` over `UDP`, `WebRTC`).
- **Multiplayer gaming, telemetry, metrics, and IoT:** Fresh state or samples matter more than every historical packet (`1%` dropped telemetry or position packet is often acceptable).
- **Low-overhead request/response or edge transport:** **DNS** (typically small queries over `UDP`), service discovery or health probes, and **QUIC / HTTP/3** (runs over `UDP` to avoid TCP head-of-line blocking and speed up connection setup).

<div align="center">
  <img src="diagrams/udp.svg" width="1200" />
</div>

<br>

---

## Ports and Sockets

### Ports

Ports are **16-bit** numbers (`0–65535`) on a host that multiplex traffic to specific processes or services:

- **Well-known / System ports (`0–1023`):** Standard protocols (`80` HTTP, `443` HTTPS, `22` SSH, `53` DNS).
- **Registered ports (`1024–49151`):** Common app or datastore defaults (`5432` PostgreSQL, `6379` Redis, `9092` Kafka).
- **Ephemeral / Dynamic ports (`49152–65535` or OS-configured range):** Short-lived client ports assigned for outbound connections.

### Sockets

A socket represents one end of a network communication channel, uniquely identified in TCP/IP by a **5-tuple**:

$$\text{Socket 5-Tuple} = (\text{Protocol},\ \text{Source IP},\ \text{Source Port},\ \text{Destination IP},\ \text{Destination Port})$$

- **Server vs. client binding:** A listening server socket binds `(Protocol, Local IP, Service Port)` and accepts connections distinguished by client `(Source IP, Source Port)`.

### Bottlenecks and Watch-Outs

- **Ephemeral port exhaustion:** Opening too many outbound connections from a single client or NAT IP to the same `(Dest IP, Dest Port)` can exhaust available source ports → reuse connections via pooling or keep-alive, or add more client or NAT IPs.
- **File descriptor and connection limits:** Each open socket uses OS file descriptors and kernel memory → tune `ulimit` or kernel limits and cap pool sizes to protect downstream services.

<div align="center">
  <img src="diagrams/ports_sockets.svg" width="1200" />
</div>
