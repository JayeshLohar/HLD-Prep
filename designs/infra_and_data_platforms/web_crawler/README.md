---
id: "48"
title: Web Crawler
category: infra_and_data_platforms
tier: 1
concepts: [probabilistic_data_structures, messaging_event_driven, scalability_patterns, networking, storage_systems]
status: todo        # todo | in-progress | done | revised
---

# 48. Web Crawler

**Tests:** URL frontier, politeness, Bloom-filter dedup, distributed workers
**Also covers:** Search indexer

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
