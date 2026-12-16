---
id: "09"
title: Twitter / News Feed
category: social_and_communication
tier: 1
concepts: [caching, scalability_patterns, messaging_event_driven, partitioning_sharding, data_modelling, nosql_systems]
status: todo        # todo | in-progress | done | revised
---

# 09. Twitter / News Feed

**Tests:** Fan-out on write vs read, celebrity problem, timeline cache
**Also covers:** Facebook feed, LinkedIn feed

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
