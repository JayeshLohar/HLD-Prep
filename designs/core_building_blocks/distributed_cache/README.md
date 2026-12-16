---
id: "03"
title: Distributed Cache (Redis / Memcached)
category: core_building_blocks
tier: 1
concepts: [caching, partitioning_sharding, probabilistic_data_structures, replication, reliability_resilience]
status: todo        # todo | in-progress | done | revised
---

# 03. Distributed Cache (Redis / Memcached)

**Tests:** Consistent hashing, eviction, replication, hot keys
**Also covers:** CDN edge cache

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
