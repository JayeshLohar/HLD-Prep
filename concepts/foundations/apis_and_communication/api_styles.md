# API Styles

<!--
Covers:
- REST: resources, statelessness, HATEOAS, idempotent methods
- RPC, gRPC, Protocol Buffers
- GraphQL: queries, mutations, over-fetching and under-fetching, the N+1 problem
- SOAP (awareness only)
-->

## REST

REST (Representational State Transfer) is an architectural style over HTTP. It models domain entities as **resources** and manipulates them using standard HTTP verbs and media types.

### Core Concepts

- **Resources:** Domain nouns identified by URIs (such as `/orders` or `/orders/{order_id}/items`). Clients exchange representations of state (usually JSON) rather than raw database rows.
- **Statelessness:** Every request carries all the context needed to process it. Servers store no client session state between requests → horizontal scaling and load balancing stay simple.
- **HATEOAS (Hypermedia as the Engine of Application State):** Responses include hypermedia links or affordances for valid next actions (such as `cancel` or `refund` only when eligible). This decouples clients from hardcoded URIs and state transitions.
  - **Watch-out:** Most real-world REST APIs stop at JSON-over-HTTP and do not implement full HATEOAS.
- **Idempotent Methods:** Running the same operation once or multiple times leaves the server in the same resulting state. Response status codes may still differ (such as `201` on first creation vs. `200` or `204` on repeat).

### HTTP Method Semantics

| HTTP Method | Idempotent? | Safe? (No State Change) | Typical Semantics & Retry Behavior |
| :--- | :--- | :--- | :--- |
| `GET` | Yes | Yes | Reads resource(s). Safe to retry freely. |
| `HEAD` / `OPTIONS` | Yes | Yes | Metadata or capability checks. Safe to retry freely. |
| `PUT` | Yes | No | Full replacement at a known URI. Repeating with the same payload produces the identical state. |
| `DELETE` | Yes | No | Deletes a resource. Repeating leaves the resource absent. |
| `POST` | No | No | Creates a subordinate resource or triggers an action. Retries risk duplicates unless guarded by an idempotency key. |
| `PATCH` | Generally No | No | Partial update. Idempotency depends on the operation (`set` is idempotent, `increment` is not). |

<div align="center">
  <img src="diagrams/rest.svg" width=1000 />
</div>

<br>

---

## RPC, gRPC, and Protocol Buffers

### RPC (Remote Procedure Call)

RPC models a network call like invoking a local function (such as `service.getUser(id)`). It focuses on **actions and operations** with explicit input and output contracts rather than resource nouns and HTTP verbs.

### gRPC

gRPC is an open-source RPC framework created at Google that runs over **HTTP/2** by default.

- **How it works:** Multiplexes multiple streams over a single TCP connection and compresses headers with HPACK.
- **Communication patterns:** Supports unary calls, client streaming, server streaming, and bidirectional streaming.
- **Operational controls:** Built-in deadlines, timeouts, and cancellation propagate across calls.

### Protocol Buffers (Protobuf)

Protobuf is an Interface Definition Language (IDL) and binary serialization format commonly paired with gRPC.

- **Schema-first:** Services and messages are defined in `.proto` files → compiled into strongly typed client and server stubs across languages.
- **Compact binary wire format:** Encodes numeric field tags and varint or fixed values instead of repeating field names like JSON → smaller payloads and faster serialization and deserialization.
- **Schema evolution:** Adding optional fields with new field numbers preserves backward and forward compatibility as long as existing field numbers and types stay unchanged.

<div align="center">
  <img src="diagrams/rpc_grpc_protobuf.svg" width=1000 />
</div>

<br>

---

## GraphQL

GraphQL is a query language and runtime (typically over HTTP) where clients declare the exact shape of data they need against a strongly typed schema.

### Core Operations

- **Queries:** Read operations that fetch fields and nested relationships in a single request. The response shape mirrors the query.
- **Mutations:** Write operations (`create`, `update`, `delete`, or domain actions) that modify server state and return updated fields in the same response.

### Over-fetching and Under-fetching

- **Over-fetching:** Receiving more fields than needed (such as a 40-field product payload for a small summary card).
- **Under-fetching:** Making multiple round-trips to assemble related data (fetching an order → then the customer → then the line items).
- **How GraphQL helps:** The client composes a single tailored selection set to avoid both problems.

### The N+1 Problem

Fetching a list of $N$ parent records triggers $1$ query for the parent list plus $N$ separate resolver queries for nested child fields:

$$\text{Total Queries} = 1 + N$$

- **Watch-out:** Large lists quickly turn a single API call into dozens or hundreds of database round-trips.
- **Mitigation:** Use request-scoped batching and caching (such as the DataLoader pattern) to collect IDs across sibling resolvers → execute batched lookups (`WHERE id IN (...)`).

<div align="center">
  <img src="diagrams/graphql.svg" width=1000 />
</div>

<br>

---

## SOAP (Awareness Only)

SOAP (Simple Object Access Protocol) is an older, protocol-heavy messaging standard (typically over HTTP or SMTP) rather than an architectural style.

- **Key characteristics:** Strict **XML** envelopes (`Envelope`, `Header`, `Body`, `Fault`), formal **WSDL** (Web Services Description Language) contracts, and WS-* extensions for security, transactions, and reliable messaging.
- **Where still seen:** Legacy enterprise integrations, banking and payment gateways, telecoms, government systems, and older B2B or ERP ecosystems.
- **When to avoid:** Rarely chosen for greenfield microservices or modern web and mobile APIs.

<div align="center">
  <img src="diagrams/soap.svg" width=1000 />
</div>

<br>

---

## Quick Comparison

| Dimension | REST | gRPC (Protobuf) | GraphQL | SOAP |
| :--- | :--- | :--- | :--- | :--- |
| **Core Model** | Resources & HTTP verbs | RPC methods & `.proto` contracts | Typed graph & client-shaped queries | XML operations & WSDL contracts |
| **Payload Format** | Typically JSON (or XML/other) | Binary (Protobuf) | JSON (query is text/GraphQL) | Strictly XML |
| **Transport** | HTTP/1.1, HTTP/2, HTTP/3 | Primarily HTTP/2 | Typically HTTP (WebSockets for subscriptions) | HTTP, SMTP, JMS, etc. |
| **Strongest Fit** | Public/CRUD APIs, HTTP caching | Low-latency internal microservices, streaming | Aggregation for complex or evolving UIs | Legacy enterprise & regulated B2B systems |

<div align="center">
  <img src="diagrams/comparison.svg" width=1000 />
</div>
