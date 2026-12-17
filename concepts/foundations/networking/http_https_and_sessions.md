# HTTP, HTTPS and sessions

<!--
Covers:
- HTTP methods, status codes, headers
- HTTP/1.0 vs 1.1 (keep-alive, pipelining) vs HTTP/2 (multiplexing, header compression, server push) vs HTTP/3 (QUIC)
- HTTPS, TLS handshake, certificates, SSL termination
- Cookies, sessions, CORS
-->

## HTTP methods, status codes, headers

- **HTTP Methods (Semantics & Safety/Idempotency):**
  - **Safe:** Does not alter server state (`GET`, `HEAD`, `OPTIONS`).
  - **Idempotent:** Calling once or multiple times yields the same server state (`GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`).
  - **Non-idempotent by default:** `POST` (creates resource or triggers non-idempotent action → use `Idempotency-Key` in HLD for safe retries) and `PATCH` (partial update; can be idempotent if expressed as a full/set operation).
- **Status Codes (By Class):**
  - **`2xx` (Success):** `200 OK`, `201 Created`, `202 Accepted` (async processing queued), `204 No Content`.
  - **`3xx` (Redirection):** `301 Moved Permanently` (cached by clients), `302 Found` / `307 Temporary Redirect` / `308 Permanent Redirect` (`307`/`308` preserve method/body), `304 Not Modified` (conditional cache hit).
  - **`4xx` (Client Error):** `400 Bad Request`, `401 Unauthorized` (unauthenticated), `403 Forbidden` (authenticated but lacks permission), `404 Not Found`, `409 Conflict` (version/state clash), `429 Too Many Requests` (rate limit / backpressure).
  - **`5xx` (Server / Upstream Error):** `500 Internal Server Error`, `502 Bad Gateway` (invalid/failed upstream response), `503 Service Unavailable` (overloaded/down → clients may retry with backoff), `504 Gateway Timeout` (upstream timed out).
- **Key Headers for HLD:**
  - **Caching:** `Cache-Control` (`max-age`, `s-maxage`, `no-store`, `stale-while-revalidate`), `ETag` / `If-None-Match`, `Last-Modified` / `If-Modified-Since`.
  - **Reliability & Routing:** `Idempotency-Key`, `Retry-After`, `Host`, `X-Request-ID` / trace context (`traceparent`), `Forwarded` / `X-Forwarded-For`.
  - **Content & Auth:** `Content-Type`, `Accept`, `Authorization`, `Cookie` / `Set-Cookie`.

<div align="center">
  <img src="diagrams/http_basics.svg" width="1000" />
</div>

<br>

---

## HTTP/1.0 vs 1.1 (keep-alive, pipelining) vs HTTP/2 (multiplexing, header compression, server push) vs HTTP/3 (QUIC)

| Feature | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
| :--- | :--- | :--- | :--- | :--- |
| **Transport Protocol** | `TCP` (typically one connection per request) | `TCP` | `TCP` | `QUIC` (built over `UDP`) |
| **Connection Reuse** | No by default | **Keep-alive** persistent connections (`Connection: keep-alive`) | Persistent multiplexed connection | Persistent connection with **Connection ID** (survives IP/network switch) |
| **Concurrency / Head-of-Line (HoL)** | Sequential per connection | **Pipelining** (rarely used → strict FIFO response order causes HoL blocking) | **Stream multiplexing** (concurrent frames over 1 TCP conn; TCP packet loss still blocks all streams) | **Independent QUIC streams** → packet loss on one stream does not block others |
| **Header Format & Compression** | Plain text | Plain text (repetitive headers per request) | Binary framing + **HPACK** compression | Binary framing + **QPACK** compression |
| **Server Push** | No | No | Defined in spec, but widely deprecated/disabled in browsers due to cache/waste issues | Dropped/deprecated in favor of preload hints/app push mechanisms |

- **HLD Takeaway:**
  - `HTTP/2` reduces TCP connections and header overhead between browsers, CDNs, and API gateways/services, but shares one TCP stream → lossy mobile/edge networks benefit from `HTTP/3` (`QUIC`), which also cuts connection setup (`0-RTT` resumption on known origins).

<div align="center">
  <img src="diagrams/http_version.svg" width="1000" />
</div>

<br>

---

## HTTPS, TLS handshake, certificates, SSL termination

- **HTTPS:** `HTTP` layered over `TLS` (Transport Layer Security) → provides **encryption** (confidentiality), **integrity** (tamper detection), and **server/client authentication**.
- **TLS Handshake (`TLS 1.2` vs `TLS 1.3`):**
  - Negotiates protocol version and cipher suite, verifies the server's digital certificate chain, and derives symmetric session keys (e.g., `AES-GCM` / `ChaCha20-Poly1305`) for fast bulk encryption.
  - `TLS 1.3` streamlines setup to **1-RTT** (saving `1 RTT` vs `TLS 1.2`'s 2-RTT handshake) and supports `0-RTT` early data with replay-risk awareness on non-idempotent requests.
- **Certificates & PKI:**
  - X.509 certificates bind a domain name (SAN) to a public key, signed by a **Certificate Authority (CA)** up to a trusted **Root CA** (via intermediate CAs).
  - Clients validate expiry, domain match, signature chain, and revocation status (`OCSP` / CRL).
- **SSL / TLS Termination:**
  - Decrypting incoming TLS traffic at an edge proxy, CDN, or load balancer so internal traffic either runs over plain `HTTP` within a trusted VPC or re-encrypts (**TLS re-encryption / end-to-end TLS**) to backend services.
  - *Trade-off:* Offloads expensive crypto/handshake CPU from app servers and lets L7 proxies inspect headers/paths, but requires clear trust boundaries inside the network and careful handling of client IP/scheme headers (`X-Forwarded-Proto`, `X-Forwarded-For`).

<div align="center">
  <img src="diagrams/https_tls.svg" width="1000" />
</div>

<br>

---

## Cookies, sessions, CORS

- **Cookies:** Small key-value data stored by the browser and automatically attached to matching requests via the `Cookie` header (set via `Set-Cookie`).
  - **Key Security & HLD Attributes:**
    - `HttpOnly`: Blocks JavaScript access (`document.cookie`) → mitigates XSS token theft.
    - `Secure`: Sends cookie only over `HTTPS`.
    - `SameSite` (`Strict`, `Lax`, `None`): Controls cross-site request attachment → primary defense against `CSRF` (`None` requires `Secure`).
    - `Domain`, `Path`, `Max-Age` / `Expires`: Scope and lifetime.
- **Sessions (Stateful vs. Stateless Auth):**
  - **Server-Side Sessions:** Server creates a random session ID, stores session state in Redis/DB, and sends ID in an `HttpOnly; Secure` cookie → easy immediate revocation/logout, requires shared session store across stateless app instances.
  - **Token-Based / Stateless (e.g., JWT):** Client sends bearer token/cookie containing signed claims → avoids DB lookup per request, but immediate revocation before expiry requires a denylist/short TTL + refresh token flow.
- **CORS (Cross-Origin Resource Sharing):**
  - A **browser security mechanism** (enforced by the browser, not a replacement for server auth) that governs whether web scripts on `Origin A` (`scheme + host + port`) can read responses from `Origin B`.
  - **Preflight (`OPTIONS`):** Triggered for non-simple requests (custom headers, `PUT`/`DELETE`, certain content types) using `Access-Control-Request-Method` and `Access-Control-Request-Headers`.
  - **Server Response Headers:** `Access-Control-Allow-Origin` (avoid `*` when `Access-Control-Allow-Credentials: true`), `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, `Access-Control-Max-Age` (caches preflight to cut extra round trips).

<div align="center">
  <img src="diagrams/cookies_sessions_cors.svg" width="1000" />
</div>