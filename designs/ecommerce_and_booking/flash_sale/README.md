---
id: "32"
title: Flash Sale (Big Billion Day)
category: ecommerce_and_booking
tier: 2
concepts: [system_level_concurrency, scalability_patterns, reliability_resilience, caching, messaging_event_driven]
status: todo        # todo | in-progress | done | revised
---

# 32. Flash Sale (Big Billion Day)

**Tests:** Inventory contention, queueing users, preventing overselling
**Also covers:** Limited drops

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
