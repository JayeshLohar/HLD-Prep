---
id: "06"
title: Distributed Counter (likes / views)
category: core_building_blocks
tier: 2
concepts: [caching, partitioning_sharding, messaging_event_driven, scalability_patterns, distributed_theory]
status: todo        # todo | in-progress | done | revised
---

# 06. Distributed Counter (likes / views)

**Tests:** Sharded counters, eventual consistency, batching writes
**Also covers:** YouTube view count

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
