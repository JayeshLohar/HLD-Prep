---
id: "34"
title: Online Auction (eBay)
category: ecommerce_and_booking
tier: 3
concepts: [real_time_systems, transactions_concurrency_control, messaging_event_driven, system_level_concurrency]
status: todo        # todo | in-progress | done | revised
---

# 34. Online Auction (eBay)

**Tests:** Real-time bidding, consistency, auction close
**Also covers:** Bidding systems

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
