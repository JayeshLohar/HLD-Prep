# Communication Patterns

<!--
Covers:
- Synchronous vs asynchronous communication
- Polling, long polling, Server-Sent Events, WebSockets, WebRTC
- Webhooks
-->

## Synchronous vs. Asynchronous Communication

### Synchronous Communication

The caller sends a request and **waits (blocks or awaits completion)** for the downstream service to process it and return a response before continuing that workflow step (such as REST or gRPC over HTTP).

- **Pros:** Simple mental model, immediate response or status, and direct error propagation to the caller.
- **Cons:** Tighter temporal coupling, compounding latency across call chains, and cascading failures if downstream services slow down or fail.
- **Mitigations:** Use timeouts, retries with jitter, bulkheads, and circuit breakers.

### Asynchronous Communication

The caller dispatches a message, event, or job—typically through a broker, queue, or background worker—and **moves on without waiting** for end-to-end execution to finish (such as SQS, SNS, Kafka, or background jobs).

- **Pros:** Decouples producers and consumers in time and scale, absorbs traffic bursts and spikes, and improves resilience when downstream consumers lag.
- **Cons:** Eventual consistency and harder end-to-end tracing or debugging.
- **Watch-outs:** Requires handling retries, duplicate or out-of-order delivery, and dead-letter queues (DLQs).

<div align="center">
  <img src="diagrams/sync_vs_async_communication.svg" width="1000" />
</div>

<br>

---

## Polling, Long Polling, Server-Sent Events, WebSockets, and WebRTC

### Patterns

- **Short Polling:** The client periodically sends requests at a fixed interval (such as every 5 seconds) asking if there are updates and receives an immediate response with empty or new data.
  - **Key trade-offs:** Easy to implement and stateless over HTTP, but wastes bandwidth and requests during idle periods and adds latency up to the poll interval.
- **Long Polling:** The client sends a request that the server **holds open** until new data is available or a timeout expires. Once data arrives or a timeout hits, the client immediately opens a new request.
  - **Key trade-offs:** Lower update latency than short polling without constant empty responses, but stays half-duplex and request-driven and adds connection and timeout management overhead at scale.
- **Server-Sent Events (SSE):** A **unidirectional** stream (`server → client`) over standard **HTTP** (`Content-Type: text/event-stream`) with automatic browser reconnection and event IDs (`Last-Event-ID`).
  - **Key trade-offs:** Strong fit for live feeds, notifications, LLM token streaming, and dashboards where clients only receive updates. Works cleanly with standard HTTP and proxies, but lacks native client-to-server streaming.
- **WebSockets:** A **full-duplex, persistent bidirectional** messaging channel upgraded from HTTP (`Upgrade: websocket`) over TCP.
  - **Key trade-offs:** Supports low-latency two-way messaging (chat, collaborative cursors, multiplayer games, trading tickers), but keeps stateful long-lived connections that require connection draining, load-balancer awareness, heartbeats or ping-pong frames, and custom subprotocol or auth handling.
- **WebRTC (Web Real-Time Communication):** Peer-to-peer (or SFU or MCU-routed) **low-latency audio, video, and binary data** transport built on UDP, SRTP, and SCTP with ICE, STUN, and TURN for NAT traversal.
  - **Key trade-offs:** Built for real-time media calls, screen sharing, and peer data channels with minimal delay, but requires more complex signaling and NAT or firewall traversal infrastructure (TURN relays) than standard HTTP or WebSocket APIs.

### Pattern Comparison

| Pattern | Direction | Protocol / Transport | Best Fit |
| :--- | :--- | :--- | :--- |
| **Polling** | Client → Server (periodic) | HTTP | Simple status checks where multi-second delay is fine |
| **Long Polling** | Client → Server (held open) | HTTP | Legacy or simple near-real-time updates without WebSockets |
| **SSE** | Server → Client (stream) | HTTP (`text/event-stream`) | Live feeds, notifications, AI token or event streams |
| **WebSockets** | Bidirectional (persistent) | HTTP upgrade → WS over TCP | Chat, live collaboration, bidirectional real-time apps |
| **WebRTC** | Bidirectional / P2P or media relay | UDP / SRTP / SCTP (ICE/STUN/TURN) | Voice or video calls, streaming media, low-latency peer data |

<div align="center">
  <img src="diagrams/polling_longpolling_sse_websockets_webrtc.svg" width="1000" />
</div>

<br>

---

## Webhooks

### How It Works

Webhooks are **user-defined HTTP callbacks** (reverse APIs) where a provider pushes an event payload (`POST` with JSON) to a registered consumer URL when an event occurs (such as `payment.succeeded` or `order.shipped`).

### Reliability and Delivery Guarantees

- **At-least-once delivery:** Most webhook providers deliver **at-least-once**, so duplicates can occur. Consumers should process events **idempotently** (such as deduplicating by `event_id`).
- **Retries and backoff:** Providers typically retry failed deliveries (`5xx`, timeouts, connection errors) using exponential backoff and alert or disable endpoints after repeated failures.

### Security and Operations

- **Signature verification:** Verify HMAC signatures (such as `X-Signature` over a timestamp plus the raw payload using a shared secret) and reject stale timestamps to block spoofing and replay attacks.
- **Fast ACK + async processing:** Return `2xx` quickly after validation or enqueueing and run heavy work asynchronously so webhook timeouts do not trigger unnecessary retries.

<div align="center">
  <img src="diagrams/webhooks.svg" width="1000" />
</div>
