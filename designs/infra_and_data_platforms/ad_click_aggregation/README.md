---
id: "47"
title: Ad Click Aggregation / Real-time Analytics
category: infra_and_data_platforms
tier: 1
concepts: [batch_stream_processing, messaging_event_driven, nosql_systems, probabilistic_data_structures, reliability_resilience]
status: todo        # todo | in-progress | done | revised
---

# 47. Ad Click Aggregation / Real-time Analytics

**Tests:** Stream processing, windowing, dedup, OLAP storage, reconciliation
**Also covers:** ClickHouse dashboards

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
