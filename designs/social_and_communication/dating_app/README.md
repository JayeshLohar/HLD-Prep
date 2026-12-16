---
id: "17"
title: Dating App (Tinder)
category: social_and_communication
tier: 3
concepts: [geospatial, caching, nosql_systems, messaging_event_driven, data_modelling]
status: todo        # todo | in-progress | done | revised
---

# 17. Dating App (Tinder)

**Tests:** Geo-matching, swipe storage, recommendation queue
**Also covers:** Bumble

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
