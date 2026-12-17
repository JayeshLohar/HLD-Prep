# API styles

<!--
Covers:
- REST: resources, statelessness, HATEOAS, idempotent methods
- RPC, gRPC, Protocol Buffers
- GraphQL: queries, mutations, over-fetching and under-fetching, the N+1 problem
- SOAP (awareness only)
-->

## REST

* **Definition:** Representational State Transfer (architectural style over HTTP) modeling domain entities as **resources** manipulated via standard HTTP verbs and media types.
* **Resources:** Nouns identified by URIs (e.g., `/orders`, `/orders/{order_id}/items`). Clients exchange *representations* of state (usually JSON), not raw database rows.
* **Statelessness:** Every request contains all context needed to process it; servers hold no client session state between requests. Enables horizontal scaling and simple load balancing.
* **HATEOAS (Hypermedia as the Engine of Application State):** Responses include hypermedia links/affordances for valid next actions (e.g., `cancel`, `refund` only when eligible), decoupling clients from hardcoded URIs and state transitions. In practice, most real-world REST APIs stop at JSON-over-HTTP without full HATEOAS.
* **Idempotent Methods:** Executing the operation once or multiple times yields the same resulting server state (status codes may differ, e.g., `201` vs. `200`/`204`).

| HTTP Method | Idempotent? | Safe? (No state change) | Typical Semantics & Retry Behavior |
| :--- | :--- | :--- | :--- |
| `GET` | Yes | Yes | Read resource(s); safe to retry freely. |
| `HEAD` / `OPTIONS` | Yes | Yes | Metadata / capability checks; safe to retry. |
| `PUT` | Yes | No | Full replacement at a known URI; repeating with same payload yields identical state. |
| `DELETE` | Yes | No | Deletes resource; repeating leaves it absent. |
| `POST` | No | No | Creates subordinate resource or triggers action; retries risk duplicates unless guarded by an idempotency key. |
| `PATCH` | Generally No | No | Partial update; idempotency depends on semantics (`set` vs. `increment`). |

<div align="center">
  <img src="diagrams/rest.svg" width=1000 />
</div>

<br>

---

## RPC, gRPC, Protocol Buffers

* **RPC (Remote Procedure Call):** Models a network call like invoking a local function (`service.getUser(id)`). Focuses on **actions/operations** and explicit input/output contracts rather than resource nouns and HTTP verbs.
* **gRPC:** Open-source RPC framework created at Google using **HTTP/2** by default:
  * Multiplexed streams over a single TCP connection
  * Header compression (HPACK)
  * Unary, client-streaming, server-streaming, and bidirectional streaming
  * Built-in deadlines/timeouts and cancellation
* **Protocol Buffers (Protobuf):** Interface Definition Language (IDL) and binary serialization format commonly paired with gRPC:
  * **Schema-first:** Services and messages defined in `.proto` files; compiled into strongly typed client/server stubs across languages.
  * **Compact binary wire format:** Encodes numeric field tags and varint/fixed values instead of repeating field names like JSON → smaller payloads and faster ser/de.
  * **Schema evolution:** Adding optional fields with new field numbers preserves backward/forward compatibility when existing field numbers and types remain unchanged.

<div align="center">
  <img src="diagrams/grpc.svg" width="1000" />
</div>

<br>

---

## GraphQL

* **Definition:** Query language and runtime (typically over HTTP) where clients declare the exact shape of data they need against a strongly typed schema.
* **Queries:** Read operations fetching fields and nested relationships in a single request; response shape mirrors the query.
* **Mutations:** Write operations (`create`, `update`, `delete`, domain actions) that modify server state and return updated fields in the same response.
* **Over-fetching & Under-fetching:**
  * *Over-fetching:* Receiving more fields than needed (e.g., 40-field product payload for a summary card).
  * *Under-fetching:* Requiring multiple round-trips to assemble related data (e.g., fetching an order, then customer, then line items).
  * GraphQL mitigates both by letting the client compose a single tailored selection set.
* **The N+1 Problem:** Fetching a list of $N$ parent records triggers $1$ query for the list plus $N$ separate resolver queries for nested child fields ($N+1$ round-trips).
  * **Mitigation:** Request-scoped batching and caching (e.g., DataLoader pattern) to coalesce IDs across sibling resolvers into batched lookups (`WHERE id IN (...)`).

<div align="center">
  <img src="diagrams/graphql.svg" width="1000" />
</div>

<br>

---

## SOAP (awareness only)

* **Definition:** Simple Object Access Protocol—an older, protocol-heavy messaging standard (typically over HTTP or SMTP) rather than an architectural style.
* **Key Characteristics:** Strict **XML** envelopes (`Envelope`, `Header`, `Body`, `Fault`), formal **WSDL** (Web Services Description Language) contracts, and WS-* extensions (security, transactions, reliable messaging).
* **Where Still Seen:** Legacy enterprise integrations, banking/payment gateways, telecoms, government systems, and older B2B/ERP ecosystems. Rarely chosen for greenfield microservices or web/mobile APIs.

<div align="center">
  <img src="diagrams/soap.svg" width="1000" />
</div>

<br>

---

## Quick Comparison

| Dimension | REST | gRPC (Protobuf) | GraphQL | SOAP |
| :--- | :--- | :--- | :--- | :--- |
| **Core Model** | Resources & HTTP verbs | RPC methods & `.proto` contracts | Typed graph & client-shaped queries | XML operations & WSDL contracts |
| **Payload Format** | Typically JSON (or XML/other) | Binary (Protobuf) | JSON (query is text/GraphQL) | Strictly XML |
| **Transport** | HTTP/1.1, HTTP/2, HTTP/3 | Primarily HTTP/2 | Typically HTTP (WebSockets for subscriptions) | HTTP, SMTP, JMS, etc. |
| **Strongest Fit** | Public/CRUD APIs, HTTP caching | Low-latency internal microservices, streaming | Aggregation for complex/evolving UIs | Legacy enterprise & regulated B2B systems |

<div align="center">
  <img src="diagrams/comparison.svg" width="1000" />
</div>