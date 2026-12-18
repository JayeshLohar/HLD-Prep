# Proxies and Gateways

<!--
Covers:
- Forward proxy vs reverse proxy
- API gateway responsibilities: routing, auth, rate limiting, aggregation, transformation
-->

## Forward Proxy vs. Reverse Proxy

### Forward Proxy

Sits between clients and the outside internet, acting on behalf of the clients.

- **How it works:** Clients send outbound calls to the proxy (either explicitly or via network interception) → the proxy forwards them to external sites and hands back the replies.
- **Best for:** Company or campus egress rules, blocking domains or IPs, caching common external files, and hiding client identities.
- **Watch-outs:** Extra network delay, tricky certificate setups when inspecting encrypted traffic, and outages or slowdowns if you do not run backup proxy nodes.

### Reverse Proxy

Sits in front of backend or origin servers, acting on behalf of the servers.

- **How it works:** Clients connect to the reverse proxy as if it were the origin → the proxy routes calls to backend nodes while keeping internal architecture hidden.
- **Best for:** Load balancing, TLS termination, edge or origin caching, compression, WAF or DDoS protection, and canary rollouts.
- **Watch-outs:** Wrong forwarding headers (`X-Forwarded-For` or `Host`) can hide real user IPs or break redirects, mismatched timeouts or slow connections can hang or drop requests, and the proxy layer itself can become a traffic jam if it is not scaled.

### Forward vs. Reverse Proxy Comparison

| Dimension | Forward Proxy | Reverse Proxy |
| :--- | :--- | :--- |
| **Represents** | Clients (outbound to servers) | Servers or backends (inbound from clients) |
| **Client Awareness** | Often explicitly configured or aware | Usually invisible to the client |
| **Primary Focus** | Egress control, privacy, client caching | Ingress routing, security, load or cache offload |

<div align="center">
  <img src="diagrams/forward_vs_reverse_proxy.svg" width="1000" />
</div>

<br>

---

## API Gateway Responsibilities

### Definition

An entry point (often built on a reverse proxy or L7 engine) that manages incoming API traffic, and sometimes internal service-to-service calls, by running shared rules before requests hit backends.

- **How it works:** Catches incoming API calls, checks routing, security, traffic, and payload rules → forwards them to the right upstream service or combines responses from several services.
- **Best for:** Keeping shared API concerns in one place instead of repeating them everywhere.
- **Watch-outs:** Stuffing heavy business logic or big fan-out calls into the gateway can turn it into a slow bottleneck or shared single point of failure.

### Routing

Matches incoming requests by path, host, HTTP method, headers, or query params and sends them to the right service, version, or weighted pool.

- **How it works:** Checks ordered route rules against request details to pick an upstream cluster, rewrite paths or hosts, and split traffic for canary or blue-green releases.
- **Best for:** Clean client entry points and safe version or canary rollouts.
- **Watch-outs:** Overlapping routes, wildcard clashes, and out-of-sync configs across gateway nodes.

### Authentication and Authorization

Checks who is calling and enforces basic access rules before requests reach downstream services.

- **How it works:** Validates JWTs, OAuth2 tokens, API keys, or mTLS certs, checks scopes or roles → adds verified user or tenant headers for upstream services.
- **Best for:** Keeping token and key checks out of every microservice.
- **Watch-outs:** Cached keys or JWKS can delay revocations, clock skew can mess up expiry checks, and backends can get spoofed headers if they are reachable directly.

### Rate Limiting and Quotas

Caps burst speeds and ongoing usage per client, API key, user, tenant, IP, or route (`429 Too Many Requests`).

- **How it works:** Tracks counts or token/leaky buckets in local memory or a shared store like Redis → blocks or slows traffic over the limit.
- **Best for:** Protecting downstream services from abuse, noisy neighbors, and sudden spikes.
- **Watch-outs:** Shared NAT IPs can group unrelated users together, counters can drift across nodes, and missing `Retry-After` headers or unclear tiers confuse clients.

### Request/Response Aggregation

Combines calls to multiple backend services into one response for the client (similar to a Backend-for-Frontend or BFF pattern).

- **How it works:** Fans out sub-requests, often in parallel, and merges them into one payload for web or mobile apps.
- **Best for:** Cutting round trips and chatty mobile calls.
- **Watch-outs:** The slowest downstream call drags down the whole response, partial failures need careful fallbacks, and UI-specific orchestration can bloat a generic gateway.

### Transformation

Translates protocols, headers, paths, or payload shapes between external clients and internal services.

- **How it works:** Converts formats or protocols (like REST/JSON to gRPC), normalizes headers or query params, or trims and reshapes fields.
- **Best for:** Letting public APIs evolve without forcing internal services or legacy systems to change in lockstep.
- **Watch-outs:** Extra CPU and serialization cost on big payloads, plus brittle schemas if contracts drift.

### Operational Guardrails (Typical Extras)

Handles shared runtime basics like TLS termination, request/response logging, tracing headers, CORS, timeouts, and circuit breakers or fallbacks.

- **How it works:** Applies standard timeouts, retries, circuit rules, and trace context at the edge before or while calling backends.
- **Best for:** Consistent logs, traces, and baseline fault protection across services.
- **Watch-outs:** Upstream timeouts shorter than gateway retries can trigger retry storms.

<div align="center">
  <img src="diagrams/api_gateway_responsibilities.svg" width="1000" />
</div>
