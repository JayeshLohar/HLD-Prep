# API design practices

<!--
Covers:
- API design: naming, versioning (URI, header, query param), pagination (offset, cursor, keyset), filtering, sorting
- Idempotency keys
- API rate limiting and quotas
- Request/response compression
-->

## API design

* **Naming:**
  * Use plural nouns for collections (`/orders`, `/users/{user_id}/invoices`) and lowercase kebab-case or snake_case consistently (`payment-methods` or `payment_methods`; avoid camelCase/PascalCase mismatches across layers).
  * Use HTTP methods for actions (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) rather than verb-heavy paths (`/getOrders`, `/createUser`). For non-CRUD domain actions where a pure resource verb is awkward, use sub-resources or explicit action endpoints (`/orders/{id}/cancel`, `/payments/{id}/capture`).
  * Keep field names consistent across requests, responses, and error payloads (e.g., `created_at` in ISO-8601 UTC format everywhere).
* **Versioning:**
  * **URI path (`/v1/orders`):** Clear, explicit, easy to route/cache/inspect in logs; can cause URI churn across versions if overused.
  * **Header (`Accept: application/vnd.company.v1+json` or `X-API-Version: 1`):** Keeps URIs clean and supports content negotiation; less visible in browser/curl URLs and requires careful cache `Vary` header handling.
  * **Query parameter (`/orders?api-version=1`):** Easy to default or test ad hoc; can clutter URLs, complicate caching/proxies, and get dropped or misconfigured in client wrappers.
  * Prefer additive, backward-compatible changes within a version; reserve breaking versions for genuine contract incompatibilities and publish deprecation timelines.
* **Pagination:**
  * **Offset (`?limit=20&offset=40` or `?page=3&size=20`):** Simple and supports arbitrary page jumps (`page 5`), but degrades on large tables (`OFFSET` scans/skips rows) and suffers from drift (skipped or duplicate items) when new rows are inserted/deleted concurrently.
  * **Cursor (`?limit=20&after=eyJpZCI6MTAwfQ==`):** Uses an opaque encoded pointer (often encapsulating sort fields + tie-breaker) to fetch the next/previous slice; avoids offset drift and scales well with indexes, though arbitrary page jumps are typically omitted.
  * **Keyset / Seek (`?limit=20&after_created_at=2026-12-01T00:00:00Z&after_id=100`):** A specific cursor strategy using indexed comparison predicates (`WHERE (created_at, id) < (...)`) for fast, consistent scanning over large ordered datasets; requires a deterministic, unique sort order.
* **Filtering:**
  * Filter on indexed/allow-listed attributes using clear query syntax (e.g., `?status=paid&currency=USD&created_at[gte]=2026-01-01`).
  * Reject or ignore unknown/unsupported filter fields explicitly (`400 Bad Request`) rather than silently running unindexed full scans.
* **Sorting:**
  * Support explicit sort fields and directions (e.g., `?sort=-created_at,id` or `?sort_by=created_at&sort_order=desc`).
  * Always append a deterministic tie-breaker (such as a unique `id`) to non-unique sort columns so pagination order never jitters across pages.

<div align="center">
  <img src="diagrams/api_design.svg" width="1000" />
</div>

<br>

---

## Idempotency keys

* **Purpose:** Prevents duplicate side effects (double charges, duplicate orders, repeated state transitions) when clients retry requests after timeouts, network drops, or `5xx` responses.
* **Mechanism:**
  * Client generates a unique key (e.g., UUIDv4) and sends it in a header such as `Idempotency-Key: <uuid>` on non-idempotent writes (primarily `POST`, or guarded mutations).
  * Server hashes/records the key along with request parameters/fingerprint, execution state (`in_progress` vs. `completed`), and stored response.
* **Key Edge Cases & Rules:**
  * **Same key + same payload:** Return the cached original response (or handle concurrent in-flight duplicates with `409 Conflict` / short wait so two workers do not execute simultaneously).
  * **Same key + different payload:** Reject with `422 Unprocessable Entity` or `409 Conflict` to prevent silent payload mismatch bugs.
  * **TTL & storage:** Define a retention window (e.g., 24–72 hours) aligned with client retry windows and financial/business requirements; pair with downstream database constraints/outbox patterns where applicable.

<div align="center">
  <img src="diagrams/idempotency_keys.svg" width="1000" />
</div>

<br>

---

## API rate limiting and quotas

* **Rate Limiting (Short-term burst & throughput control):**
  * Protects upstream services and databases from spikes, noisy neighbors, and abuse over short windows (per second/minute).
  * **Token Bucket:**
    * Bucket has max **capacity** $B$ and refills at **rate** $r$ tokens/sec; each request consumes $1$ (or $k$) token(s), rejecting (`429`) when insufficient tokens remain.
    * **Burst vs. sustained rate:** Allows short spikes up to $B$ tokens while capping long-term average rate at $r$.
    * **Lazy refill & atomic updates:** Calculate elapsed tokens on arrival ($\min(B,\ \text{tokens} + \Delta t \cdot r)$) and execute check-and-decrement atomically (e.g., Redis Lua script) to prevent race conditions and avoid per-bucket background timers.
    * **Watch-outs:** Tune `capacity` vs. `refill_rate` to protect downstream bottlenecks, use consistent server/store timestamps against clock skew, and scope keys (`user_id`, `api_key`, `ip`, or `route`) to isolate noisy neighbors.
  * **Leaky Bucket:**
    * Models incoming requests entering a fixed-size queue/bucket that drains ("leaks") at a **constant outbound rate** (e.g., 10 requests/sec) to downstream processors.
    * **Traffic smoothing vs. queue overflow:** Absorbs bursts up to queue capacity while enforcing a steady output pace; excess requests beyond queue capacity are dropped/rejected (`429`) or delayed.
    * **Trade-offs & watch-outs:** Great for protecting rate-sensitive downstream workers or third-party APIs from sudden bursts, but adds queuing latency under sustained load and can starve bursty traffic if the drain rate is too low.
  * **Fixed Window Counter:**
    * Partitions time into discrete, non-overlapping intervals (e.g., `10:00:00–10:00:59`, `10:01:00–10:01:59`) with a single counter per key/window that resets at each boundary.
    * **Simplicity & low memory:** Very easy to implement in Redis (`INCR` + `EXPIRE` on window key) with minimal storage overhead per active key.
    * **Boundary spike vulnerability:** A client can send up to the full limit near the end of window $1$ and another full limit right at the start of window $2$, effectively doubling throughput across the boundary.
  * **Sliding Window Log:**
    * Stores a timestamp (or sorted-set entry) for every accepted request within the rolling window `[t - W, t]`, evicting expired timestamps older than `t - W` and counting remaining entries.
    * **Exact rolling accuracy:** Eliminates fixed-window boundary burst loopholes because the window moves continuously with each request.
    * **Memory & compute cost:** Storing per-request timestamps consumes noticeably more memory and sorted-set/trim overhead under high request rates per key.
  * **Sliding Window Counter (Hybrid):**
    * Approximates a rolling window by weighting the **previous window's count** by its overlap fraction with the current window plus the **current window's count** (e.g., $\text{prev\_count} \times \frac{W - \Delta t}{W} + \text{curr\_count}$).
    * **Balanced accuracy & efficiency:** Smooths out boundary spikes much better than a fixed window while keeping memory usage tiny and predictable (only two counter keys per window pair).
    * **Approximation trade-off:** Assumes uniform request distribution across the prior window, so sharp bursts concentrated at the very end of the previous window can still cause minor estimation drift.
* **Quotas (Sustained allocation over longer periods):**
  * Caps total usage per consumer/API key/plan over larger windows (hourly, daily, monthly) or billing cycles—often used for monetization, tier enforcement, or fair-share governance.
* **Client Signaling & Headers:**
  * Return `429 Too Many Requests` when throttled, ideally with `Retry-After` (seconds or HTTP-date) and standard rate-limit headers (`RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` or `X-RateLimit-*`).
  * Clients should use exponential backoff with jitter and respect `Retry-After` rather than tight retry loops.

<div align="center">
  <img src="diagrams/api_rate_limiting.svg" width="1000" />
</div>

<br>

---

## Request/response compression

* **How It Works:** Negotiated via HTTP headers—clients send `Accept-Encoding: gzip, br, zstd` and servers compress eligible bodies and set `Content-Encoding` (e.g., `Content-Encoding: gzip` or `br`). Requests can also be compressed (`Content-Encoding`) when uploading large JSON/NDJSON/CSV payloads if the server supports it.
* **Common Encodings:**
  * **`gzip`:** Widely supported across virtually all clients, proxies, CDNs, and servers; balanced compression ratio and CPU speed.
  * **`br` (Brotli):** Often achieves higher compression ratios than `gzip` on text/JSON payloads, especially at higher quality levels, though higher compression settings cost more CPU.
  * **`zstd` (Zstandard):** Fast compression and very fast decompression with strong ratios; increasingly supported at edge/proxy and service-to-service layers.
* **Practical Trade-offs:**
  * **Skip tiny payloads:** Below ~1 KB, compression overhead can exceed savings or even bloat size.
  * **Skip already-compressed data:** Do not re-compress JPEG/PNG/WebP images, MP4/WebM video, ZIP/GZIP archives, or encrypted blobs.
  * **Watch CPU & security:** High compression levels on dynamic traffic can saturate CPU; avoid compressing sensitive secrets mixed with attacker-controlled input on TLS responses where compression side-channel attacks (like CRIME/BREACH) are relevant.

<div align="center">
  <img src="diagrams/request_response_compression.svg" width="1000" />
</div>
