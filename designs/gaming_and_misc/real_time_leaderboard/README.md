---
id: "57"
title: Real-time Leaderboard
category: gaming_and_misc
tier: 2
concepts: [caching, partitioning_sharding, data_modelling, scalability_patterns, real_time_systems]
status: todo        # todo | in-progress | done | revised
---

# 57. Real-time Leaderboard

**Tests:** Redis sorted sets, sharded ranking
**Also covers:** Gaming ranks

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
