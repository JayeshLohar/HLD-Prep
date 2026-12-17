# Communication patterns

<!--
Covers:
- Synchronous vs asynchronous communication
- Polling, long polling, Server-Sent Events, WebSockets, WebRTC
- Webhooks
-->

## Synchronous vs asynchronous communication

* **Synchronous Communication:** The caller sends a request and **waits (blocks or awaits completion)** for the downstream service to process it and return a response before continuing that workflow step (e.g., REST/gRPC over HTTP).
  * *Pros:* Simple mental model, immediate response/status, direct error propagation to the caller.
  * *Cons:* Tighter temporal coupling, latency compounds across call chains, cascading failures if downstream services slow down or fail (mitigate with timeouts, retries + jitter, bulkheads, and circuit breakers).
* **Asynchronous Communication:** The caller dispatches a message/event/job—typically via a broker, queue, or background worker—and **moves on without waiting** for end-to-end execution to finish (e.g., SQS/SNS, Kafka, background jobs).
  * *Pros:* Decouples producers and consumers in time and scale, absorbs traffic bursts/spikes, improves resilience when downstream consumers lag.
  * *Cons:* Eventual consistency, harder end-to-end tracing/debugging, requires handling retries, duplicate/out-of-order delivery, and dead-letter queues (DLQs).

<div align="center">
  <img src="diagrams/sync_vs_async_communication.svg" width="1000" />
</div>

<br>

---

## Polling, long polling, Server-Sent Events, WebSockets, WebRTC

* **Short Polling:** Client periodically sends requests at a fixed interval (e.g., every 5s) asking "any updates?" and gets an immediate response (empty or new data).
  * *Trade-off:* Very easy to implement and stateless over HTTP, but wastes bandwidth/requests on idle periods and introduces latency up to the poll interval.
* **Long Polling:** Client sends a request that the server **holds open** until new data is available or a timeout expires; once data arrives (or timeout hits), the client immediately opens a new request.
  * *Trade-off:* Lower update latency than short polling without constant empty responses, but still half-duplex/request-driven and adds connection/timeout management overhead at scale.
* **Server-Sent Events (SSE):** A **unidirectional** stream (`server → client`) over standard **HTTP** (`Content-Type: text/event-stream`) with automatic browser reconnection and event IDs (`Last-Event-ID`).
  * *Trade-off:* Great for live feeds, notifications, LLM token streaming, and dashboards where clients only receive updates; works cleanly with standard HTTP/proxies, but lacks native client-to-server streaming.
* **WebSockets:** A **full-duplex, persistent bidirectional** messaging channel upgraded from HTTP (`Upgrade: websocket`) over TCP.
  * *Trade-off:* Low-latency two-way messaging (chat, collaborative cursors, multiplayer games, trading tickers), but maintains stateful long-lived connections that require connection draining, load-balancer awareness, heartbeats/ping-pong, and custom subprotocols/auth handling.
* **WebRTC (Web Real-Time Communication):** Peer-to-peer (or SFU/MCU-routed) **low-latency audio, video, and binary data** transport built on UDP/SRTP/SCTP with ICE, STUN, and TURN for NAT traversal.
  * *Trade-off:* Built for real-time media calls, screen sharing, and peer data channels with minimal delay; more complex signaling and NAT/firewall traversal infrastructure (TURN relays) than standard HTTP/WebSocket APIs.

| Pattern | Direction | Protocol / Transport | Best Fit |
| :--- | :--- | :--- | :--- |
| **Polling** | Client → Server (periodic) | HTTP | Simple status checks where multi-second delay is fine |
| **Long Polling** | Client → Server (held open) | HTTP | Legacy/simple near-real-time updates without WebSockets |
| **SSE** | Server → Client (stream) | HTTP (`text/event-stream`) | Live feeds, notifications, AI token/event streams |
| **WebSockets** | Bidirectional (persistent) | HTTP upgrade → WS over TCP | Chat, live collaboration, bidirectional real-time apps |
| **WebRTC** | Bidirectional / P2P or media relay | UDP / SRTP / SCTP (ICE/STUN/TURN) | Voice/video calls, streaming media, low-latency peer data |

<div align="center">
  <img src="diagrams/polling_longpolling_sse_websockets_webrtc.svg" width="1000" />
</div>

<br>

---

## Webhooks

* **Definition:** **User-defined HTTP callbacks** (reverse APIs) where a provider pushes an event payload (`POST` with JSON) to a registered consumer URL when something happens (e.g., `payment.succeeded`, `order.shipped`).
* **Reliability & Delivery Guarantees:**
  * Most webhook providers deliver **at-least-once**, meaning duplicates can occur—consumers should process events **idempotently** (e.g., deduplicating by `event_id`).
  * Providers typically retry failed deliveries (`5xx`, timeouts, connection errors) using exponential backoff and disable/alert on repeated failures.
* **Security & Operations:**
  * **Signature verification:** Verify HMAC signatures (e.g., `X-Signature` over timestamp + raw payload using a shared secret) and reject stale timestamps to prevent spoofing and replay attacks.
  * **Fast ACK + async processing:** Return `2xx` quickly after validation/enqueueing and process heavy work asynchronously so webhook timeouts do not trigger unnecessary retries.

<div align="center">
  <img src="diagrams/webhooks.svg" width="1000" />
</div>