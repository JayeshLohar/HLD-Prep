---
id: "49"
title: Top-K / Trending (Heavy Hitters)
category: infra_and_data_platforms
tier: 2
concepts: [probabilistic_data_structures, batch_stream_processing, caching, scalability_patterns]
status: todo        # todo | in-progress | done | revised
---

# 49. Top-K / Trending (Heavy Hitters)

**Tests:** Count-min sketch, sliding windows, streaming aggregation
**Also covers:** Trending hashtags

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
