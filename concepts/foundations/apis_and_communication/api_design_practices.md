# API Design Practices

<!--
Covers:
- API design: naming, versioning (URI, header, query param), pagination (offset, cursor, keyset), filtering, sorting
- Idempotency keys
- API rate limiting and quotas
- Request/response compression
-->

## API Design

### Naming

- **Collections and casing:** Use plural nouns for collections (`/orders`, `/users/{user_id}/invoices`) and lowercase kebab-case or snake_case consistently (`payment-methods` or `payment_methods`). Avoid `camelCase` or `PascalCase` mismatches across layers.
- **HTTP methods and actions:** Use HTTP methods for actions (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) rather than verb-heavy paths (`/getOrders`, `/createUser`). For non-CRUD domain actions where a pure resource verb is awkward, use sub-resources or explicit action endpoints (`/orders/{id}/cancel`, `/payments/{id}/capture`).
- **Field consistency:** Keep field names and formats consistent across requests, responses, and error payloads (such as `created_at` in ISO-8601 UTC format everywhere).

### Versioning

- **URI path (`/v1/orders`):** Clear, explicit, and easy to route, cache, and inspect in logs. Can cause URI churn across versions if overused.
- **Header (`Accept: application/vnd.company.v1+json` or `X-API-Version: 1`):** Keeps URIs clean and supports content negotiation. Less visible in browser or `curl` URLs and requires careful cache `Vary` header handling.
- **Query parameter (`/orders?api-version=1`):** Easy to default or test ad hoc. Can clutter URLs, complicate caching and proxies, and get dropped or misconfigured in client wrappers.
- **Rule of thumb:** Prefer additive, backward-compatible changes within a version. Reserve breaking versions for genuine contract incompatibilities and publish deprecation timelines.

### Pagination

- **Offset (`?limit=20&offset=40` or `?page=3&size=20`):** Simple and supports arbitrary page jumps (`page 5`). Degrades on large tables (`OFFSET` scans and skips rows) and suffers from drift (skipped or duplicate items) when new rows are inserted or deleted concurrently.
- **Cursor (`?limit=20&after=eyJpZCI6MTAwfQ==`):** Uses an opaque encoded pointer (often encapsulating sort fields plus a tie-breaker) to fetch the next or previous slice. Avoids offset drift and scales well with indexes, though arbitrary page jumps are typically omitted.
- **Keyset / Seek (`?limit=20&after_created_at=2026-12-01T00:00:00Z&after_id=100`):** A specific cursor strategy using indexed comparison predicates (`WHERE (created_at, id) < (...)`) for fast, consistent scanning over large ordered datasets. Requires a deterministic, unique sort order.

### Filtering

- **Indexed allow-lists:** Filter on indexed or allow-listed attributes using clear query syntax (such as `?status=paid&currency=USD&created_at[gte]=2026-01-01`).
- **Watch-out:** Reject or ignore unknown or unsupported filter fields explicitly (`400 Bad Request`) rather than silently running unindexed full scans.

### Sorting

- **Explicit order:** Support explicit sort fields and directions (such as `?sort=-created_at,id` or `?sort_by=created_at&sort_order=desc`).
- **Deterministic tie-breaker:** Always append a deterministic tie-breaker (such as a unique `id`) to non-unique sort columns so pagination order never jitters across pages.

<div align="center">
  <img src="diagrams/api_design.svg" width="1200" />
</div>

<br>

---

## Idempotency Keys

### Purpose

Prevents duplicate side effects (double charges, duplicate orders, repeated state transitions) when clients retry requests after timeouts, network drops, or `5xx` responses.

### How It Works

1. The client generates a unique key (such as a UUIDv4) and sends it in a header (such as `Idempotency-Key: <uuid>`) on non-idempotent writes (primarily `POST`, or guarded mutations).
2. The server hashes or records the key along with request parameters or a payload fingerprint, execution state (`in_progress` vs. `completed`), and the stored response.

### Edge Cases and Rules

- **Same key + same payload:** Return the cached original response, or handle concurrent in-flight duplicates with `409 Conflict` or a short wait so two workers do not execute simultaneously.
- **Same key + different payload:** Reject with `422 Unprocessable Entity` or `409 Conflict` to prevent silent payload mismatch bugs.
- **TTL and storage:** Define a retention window (such as 24 to 72 hours) aligned with client retry windows and business or financial requirements. Pair with downstream database constraints or outbox patterns where applicable.

<div align="center">
  <img src="diagrams/idempotency_keys.svg" width="1200" />
</div>

<br>

---

## API Rate Limiting and Quotas

### Rate Limiting Algorithms

Rate limiting controls short-term bursts and throughput over short windows (per second or minute) to protect upstream services and databases from spikes, noisy neighbors, and abuse.

- **Token Bucket:**
  - **How it works:** A bucket holds a maximum capacity $B$ and refills at rate $r$ tokens per second. Each request consumes $1$ (or $k$) token(s) and receives `429` when insufficient tokens remain.
  - **Burst vs. sustained rate:** Allows short spikes up to $B$ tokens while capping long-term average rate at $r$.
  - **Lazy refill and atomic updates:** Compute available tokens on arrival and execute check-and-decrement atomically (such as via a Redis Lua script) to prevent race conditions and avoid per-bucket background timers.
  - **Pros:** Naturally models bursts without dropping valid short spikes; clean fit for API gateways.
  - **Cons:** Slightly more complex state/math than fixed counters; misconfigured `B` can still overwhelm fragile downstream pools.
  - **Watch-outs:** Tune `capacity` against `refill_rate` to protect downstream bottlenecks, use consistent server or store timestamps against clock skew, and scope keys (`user_id`, `api_key`, `ip`, or `route`) to isolate noisy neighbors.

    $$\text{tokens}_{\text{avail}} = \min\left(B,\ \text{tokens} + \Delta t \cdot r\right)$$
- **Leaky Bucket:**
  - **How it works:** Incoming requests enter a fixed-size queue or bucket that drains ("leaks") at a constant outbound rate (such as 10 requests per second) to downstream processors.
  - **Traffic smoothing vs. queue overflow:** Absorbs bursts up to queue capacity while enforcing a steady output pace. Excess requests beyond queue capacity are dropped or rejected (`429`) or delayed.
  - **Pros:** Keeps downstream workers or rate-limited third-party APIs on a predictable cadence.
  - **Cons:** Queuing adds tail latency, and deep queues can mask overload until timeouts cascade.
  - **Watch-outs:** Bound queue depth strictly, separate synchronous rejection from async shaping, and avoid starving bursty traffic with an overly conservative drain rate.
- **Fixed Window Counter:**
  - **How it works:** Partitions time into discrete, non-overlapping intervals (such as `10:00:00–10:00:59`, `10:01:00–10:01:59`) with a single counter per key and window that resets at each boundary.
  - **Pros:** Easy to implement in Redis (`INCR` plus `EXPIRE` on the window key) with minimal memory overhead.
  - **Cons:** Vulnerable to boundary spikes because a client can send up to the full limit near the end of window $1$ and another full limit right at the start of window $2$, effectively doubling throughput across the boundary.
  - **Watch-outs:** Ensure `EXPIRE` is set atomically with creation so orphaned keys never leak, and avoid using it alone on strict billing/abuse endpoints.
- **Sliding Window Log:**
  - **How it works:** Stores a timestamp (or sorted-set entry) for every accepted request within rolling window $[t - W, t]$, evicting timestamps older than `t - W` and counting remaining entries.
  - **Pros:** Exact rolling accuracy without fixed-window boundary loopholes.
  - **Cons:** High memory and sorted-set/trim overhead under high request rates per key.
  - **Watch-outs:** Prune expired entries on both reads and writes, and cap cardinality for high-QPS anonymous keys.
- **Sliding Window Counter (Hybrid):**
  - **How it works:** Approximates a rolling window by weighting the previous window's count by its overlap fraction with the current window and adding the current window's count:

$$\text{estimated\_count} = \text{prev\_count} \times \frac{W - \Delta t}{W} + \text{curr\_count}$$

  - **Pros:** Smooths boundary spikes much better than a fixed window while keeping memory low with two counter keys per window pair.
  - **Cons:** Assumes uniform request distribution across the prior window, so bursts concentrated at the end of the previous window can cause minor estimation drift.
  - **Watch-outs:** Handle clock resets/TTL races cleanly, and add a small safety margin if enforcing hard contractual caps.

### Quotas

Quotas cap total usage per consumer, API key, or plan over longer periods (hourly, daily, monthly, or billing cycles) for monetization, tier enforcement, or fair-share governance.

- **How it works:** Track cumulative units (requests, tokens, compute seconds, or bytes) per tenant/billing period → enforce soft alerts/overages or hard rejections once the budget is exhausted.
- **Rate limits vs. quotas:** Rate limits protect **instantaneous capacity** (seconds/minutes); quotas protect **budget and fairness** (hours/days/months).
- **Watch-outs:** Separate metered billing counters from Redis cache-eviction policies (do not evict active quota state under memory pressure), handle timezone/cycle rollovers idempotently, and reconcile async usage events before invoicing.

### Client Signaling and Headers

- **Throttling response:** Return `429 Too Many Requests` when throttled, ideally with `Retry-After` (seconds or HTTP-date) and rate-limit headers (`RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, or `X-RateLimit-*`).
- **Client retry behavior:** Clients should use exponential backoff with jitter and respect `Retry-After` rather than running tight retry loops.
- **Practical extras:**
  - Prefer **fail-open** (with alerts) on non-critical read caches if the limiter cluster is down, and **fail-closed** only on high-risk abuse/auth/spend endpoints.
  - Use **hierarchical keys** (e.g., `global route cap` + `tenant cap` + `user/IP cap`) so one noisy customer cannot exhaust shared capacity.

<div align="center">
  <img src="diagrams/api_rate_limiting.svg" width="1200" />
</div>

<br>

---

## Request/Response Compression

### How It Works

Compression is negotiated via HTTP headers. Clients send `Accept-Encoding: gzip, br, zstd` and servers compress eligible bodies and return `Content-Encoding` (such as `Content-Encoding: gzip` or `br`). Clients can also compress request bodies (`Content-Encoding`) when uploading large JSON, NDJSON, or CSV payloads if the server supports it.

### Common Encodings

- **`gzip`:** Widely supported across clients, proxies, CDNs, and servers with balanced compression ratio and CPU speed.
- **`br` (Brotli):** Often achieves higher compression ratios than `gzip` on text or JSON payloads, especially at higher quality levels, though higher settings cost more CPU.
- **`zstd` (Zstandard):** Delivers fast compression and very fast decompression with strong ratios, with growing support across edge proxies and service-to-service traffic.

### Trade-Offs and Watch-Outs

- **Skip tiny payloads:** Below roughly 1 KB, compression overhead can outweigh savings or increase payload size.
- **Skip already-compressed data:** Do not re-compress JPEG, PNG, or WebP images, MP4 or WebM video, ZIP or GZIP archives, or encrypted data.
- **CPU and security:** High compression levels on dynamic traffic can saturate CPU. Avoid compressing sensitive secrets mixed with attacker-controlled input on TLS responses where compression side-channel attacks (such as CRIME or BREACH) apply.

<div align="center">
  <img src="diagrams/request_response_compression.svg" width="1200" />
</div>
