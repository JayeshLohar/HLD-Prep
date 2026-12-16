---
id: "16"
title: Social Graph (LinkedIn connections)
category: social_and_communication
tier: 3
concepts: [data_modelling, nosql_systems, partitioning_sharding, caching, search_systems]
status: todo        # todo | in-progress | done | revised
---

# 16. Social Graph (LinkedIn connections)

**Tests:** Graph storage, degrees of separation, friend suggestions
**Also covers:** Facebook friends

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
