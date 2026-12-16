---
id: "55"
title: Web Analytics (Google Analytics)
category: infra_and_data_platforms
tier: 3
concepts: [batch_stream_processing, messaging_event_driven, nosql_systems, probabilistic_data_structures]
status: todo        # todo | in-progress | done | revised
---

# 55. Web Analytics (Google Analytics)

**Tests:** Event ingestion, sessionisation, aggregation
**Also covers:** Mixpanel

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
