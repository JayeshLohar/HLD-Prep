---
id: "02"
title: Distributed Rate Limiter
category: core_building_blocks
tier: 1
concepts: [probabilistic_data_structures, caching, reliability_resilience, apis_and_communication, system_level_concurrency]
status: todo        # todo | in-progress | done | revised
---

# 02. Distributed Rate Limiter

**Tests:** Token bucket, sliding window, Redis + Lua, distributed counters
**Also covers:** API throttling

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
