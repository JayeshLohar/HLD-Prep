# HTTP, HTTPS, and Sessions

<!--
Covers:
- HTTP methods, status codes, headers
- HTTP/1.0 vs 1.1 (keep-alive, pipelining) vs HTTP/2 (multiplexing, header compression, server push) vs HTTP/3 (QUIC)
- HTTPS, TLS handshake, certificates, SSL termination
- Cookies, sessions, CORS
-->

## HTTP Methods, Status Codes, and Headers

### HTTP Methods

- **Safe methods:** Do not alter server state (`GET`, `HEAD`, `OPTIONS`).
- **Idempotent methods:** Calling once or multiple times yields the same server state (`GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`).
- **Non-idempotent by default:**
  - `POST`: Creates a resource or triggers a non-idempotent action → use `Idempotency-Key` for safe retries.
  - `PATCH`: Applies a partial update → can be idempotent when expressed as a full or set operation.

### Status Codes

- **`2xx` (Success):** `200 OK`, `201 Created`, `202 Accepted` (async processing queued), `204 No Content`.
- **`3xx` (Redirection):** `301 Moved Permanently` (cached by clients), `302 Found`, `307 Temporary Redirect`, `308 Permanent Redirect` (`307` and `308` preserve method and body), `304 Not Modified` (conditional cache hit).
- **`4xx` (Client Error):** `400 Bad Request`, `401 Unauthorized` (unauthenticated), `403 Forbidden` (authenticated but lacks permission), `404 Not Found`, `409 Conflict` (version or state clash), `429 Too Many Requests` (rate limit or backpressure).
- **`5xx` (Server or Upstream Error):** `500 Internal Server Error`, `502 Bad Gateway` (invalid or failed upstream response), `503 Service Unavailable` (overloaded or down → clients may retry with backoff), `504 Gateway Timeout` (upstream timed out).

### Key Headers

- **Caching:** `Cache-Control` (`max-age`, `s-maxage`, `no-store`, `stale-while-revalidate`), `ETag` and `If-None-Match`, `Last-Modified` and `If-Modified-Since`.
- **Reliability and routing:** `Idempotency-Key`, `Retry-After`, `Host`, `X-Request-ID` or trace context (`traceparent`), `Forwarded` or `X-Forwarded-For`.
- **Content and auth:** `Content-Type`, `Accept`, `Authorization`, `Cookie` and `Set-Cookie`.

<div align="center">
  <img src="diagrams/http_basics.svg" width="1000" />
</div>

<br>

---

## HTTP/1.0 vs. HTTP/1.1 vs. HTTP/2 vs. HTTP/3

### Protocol Comparison

| Feature | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
| :--- | :--- | :--- | :--- | :--- |
| **Transport Protocol** | `TCP` (typically one connection per request) | `TCP` | `TCP` | `QUIC` (built over `UDP`) |
| **Connection Reuse** | No by default | **Keep-alive** persistent connections (`Connection: keep-alive`) | Persistent multiplexed connection | Persistent connection with **Connection ID** (survives IP or network switch) |
| **Concurrency / Head-of-Line (HoL)** | Sequential per connection | **Pipelining** (rarely used → strict FIFO response order causes HoL blocking) | **Stream multiplexing** (concurrent frames over 1 TCP connection; TCP packet loss still blocks all streams) | **Independent QUIC streams** → packet loss on one stream does not block others |
| **Header Format & Compression** | Plain text | Plain text (repetitive headers per request) | Binary framing + **HPACK** compression | Binary framing + **QPACK** compression |
| **Server Push** | No | No | Defined in spec, but widely deprecated or disabled in browsers due to cache and waste issues | Dropped or deprecated in favor of preload hints or app push mechanisms |

- **Rule of thumb:** `HTTP/2` reduces TCP connections and header overhead across browsers, CDNs, and API gateways or services, but shares one TCP stream. Lossy mobile or edge networks benefit from `HTTP/3` (`QUIC`), which also speeds up connection setup (`0-RTT` resumption on known origins).

<div align="center">
  <img src="diagrams/http_version.svg" width="1000" />
</div>

<br>

---

## HTTPS, TLS Handshake, Certificates, and SSL Termination

### HTTPS and TLS Handshake

- **How it works:** HTTPS layers `HTTP` over `TLS` (Transport Layer Security) → provides **encryption** (confidentiality), **integrity** (tamper detection), and **server or client authentication**.
- **Handshake steps:** Negotiates protocol version and cipher suite, verifies the server's digital certificate chain, and derives symmetric session keys (such as `AES-GCM` or `ChaCha20-Poly1305`) for fast bulk encryption.
- **`TLS 1.3` vs. `TLS 1.2`:** `TLS 1.3` streamlines setup to **1-RTT** (saving `1 RTT` over `TLS 1.2`'s 2-RTT handshake) and supports `0-RTT` early data.
  - **Watch-out:** `0-RTT` early data carries replay risk on non-idempotent requests.

### Certificates and PKI

- **How it works:** X.509 certificates bind a domain name (SAN) to a public key, signed by a **Certificate Authority (CA)** up to a trusted **Root CA** through intermediate CAs.
- **Validation:** Clients check expiry, domain match, signature chain, and revocation status (`OCSP` or CRL).

### SSL / TLS Termination

- **How it works:** Decrypts incoming TLS traffic at an edge proxy, CDN, or load balancer so internal traffic either runs over plain `HTTP` inside a trusted VPC or re-encrypts (**TLS re-encryption** or end-to-end TLS) to backend services.
- **Key trade-offs:** Offloads expensive crypto and handshake CPU from app servers and lets L7 proxies inspect headers and paths, but requires clear trust boundaries inside the network and careful handling of client IP and scheme headers (`X-Forwarded-Proto`, `X-Forwarded-For`).

<div align="center">
  <img src="diagrams/https_tls.svg" width="1000" />
</div>

<br>

---

## Cookies, Sessions, and CORS

### Cookies

Cookies are small key-value pieces of data stored by the browser and sent automatically on matching requests via the `Cookie` header (set via `Set-Cookie`).

- **Security and scope attributes:**
  - `HttpOnly`: Blocks JavaScript access (`document.cookie`) → reduces XSS token theft.
  - `Secure`: Sends the cookie only over `HTTPS`.
  - `SameSite` (`Strict`, `Lax`, `None`): Controls cross-site request attachment → primary defense against `CSRF` (`None` requires `Secure`).
  - `Domain`, `Path`, `Max-Age` or `Expires`: Controls scope and lifetime.

### Sessions

- **Server-Side Sessions:** The server creates a random session ID, stores session state in Redis or a database, and sends the ID in an `HttpOnly` and `Secure` cookie.
  - **Pros:** Easy immediate revocation or logout.
  - **Watch-outs:** Requires a shared session store across stateless app instances.
- **Token-Based / Stateless Auth (such as JWT):** The client sends a bearer token or cookie with signed claims.
  - **Pros:** Avoids a database lookup on every request.
  - **Watch-outs:** Immediate revocation before expiry requires a denylist or a short TTL with a refresh token flow.

### CORS (Cross-Origin Resource Sharing)

- **How it works:** CORS is a **browser security mechanism** (enforced by the browser, not a substitute for server auth) that controls whether web scripts on `Origin A` (`scheme + host + port`) can read responses from `Origin B`.
- **Preflight (`OPTIONS`):** Triggered for non-simple requests (custom headers, `PUT` or `DELETE`, or certain content types) using `Access-Control-Request-Method` and `Access-Control-Request-Headers`.
- **Response headers:** `Access-Control-Allow-Origin` (avoid `*` when `Access-Control-Allow-Credentials: true`), `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, and `Access-Control-Max-Age` (caches preflight responses to cut extra round trips).

<div align="center">
  <img src="diagrams/cookies_sessions_cors.svg" width="1000" />
</div>
