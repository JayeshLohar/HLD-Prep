---
id: "51"
title: Search Engine
category: infra_and_data_platforms
tier: 2
concepts: [search_systems, indexing, partitioning_sharding, batch_stream_processing, caching]
status: todo        # todo | in-progress | done | revised
---

# 51. Search Engine

**Tests:** Inverted index, sharded index, ranking
**Also covers:** Google search, product search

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
