---
id: "29"
title: Google Maps
category: location_based
tier: 3
concepts: [geospatial, storage_systems, proxies_load_balancing_cdn, batch_stream_processing, caching]
status: todo        # todo | in-progress | done | revised
---

# 29. Google Maps

**Tests:** Graph routing, map tiles, traffic-aware ETA
**Also covers:** Route planner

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
