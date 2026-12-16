---
id: "27"
title: Proximity Service (Yelp / nearby places)
category: location_based
tier: 2
concepts: [geospatial, indexing, caching, partitioning_sharding, search_systems]
status: todo        # todo | in-progress | done | revised
---

# 27. Proximity Service (Yelp / nearby places)

**Tests:** Geospatial index, radius search, read-heavy caching
**Also covers:** Google Places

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
