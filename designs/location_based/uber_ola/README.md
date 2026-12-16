---
id: "25"
title: Uber / Ola
category: location_based
tier: 1
concepts: [geospatial, real_time_systems, partitioning_sharding, messaging_event_driven, distributed_theory, system_level_concurrency]
status: todo        # todo | in-progress | done | revised
---

# 25. Uber / Ola

**Tests:** Geohash / quadtree, live location updates, matching, surge, trip state
**Also covers:** Rapido, Lyft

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
