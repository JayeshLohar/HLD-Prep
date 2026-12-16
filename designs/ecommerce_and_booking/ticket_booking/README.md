---
id: "31"
title: Ticket Booking (BookMyShow / Ticketmaster)
category: ecommerce_and_booking
tier: 1
concepts: [system_level_concurrency, transactions_concurrency_control, consensus_coordination, caching, reliability_resilience]
status: todo        # todo | in-progress | done | revised
---

# 31. Ticket Booking (BookMyShow / Ticketmaster)

**Tests:** Seat locking, distributed locks, concurrency, high-demand drops
**Also covers:** IRCTC, flight booking

## 1. Requirements and scope
Functional / non-functional, out of scope, clarifying questions.

## 2. Estimation
QPS, peak QPS, storage (with replication), bandwidth, cache memory.

## 3. API
Endpoints, request/response, idempotency, pagination.

## 4. Data model
Schema, DB choice and why, indexes, partition key.

## 5. High-level design
![high-level](diagrams/high-level.png)

## 6. Deep dives
Pick 2-3 components and go deep.

## 7. Trade-offs, bottlenecks, failure modes
Alternatives considered, SPOFs, what breaks at 10x.
