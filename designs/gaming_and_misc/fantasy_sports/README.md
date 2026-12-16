---
id: "58"
title: Fantasy Sports (Dream11)
category: gaming_and_misc
tier: 3
concepts: [scalability_patterns, real_time_systems, caching, messaging_event_driven, reliability_resilience]
status: todo        # todo | in-progress | done | revised
---

# 58. Fantasy Sports (Dream11)

**Tests:** Massive spikes at match start, live scoring, leaderboard
**Also covers:** MPL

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
