---
id: "46"
title: Metrics / Monitoring System
category: infra_and_data_platforms
tier: 1
concepts: [observability, nosql_systems, batch_stream_processing, storage_engines, scalability_patterns]
status: todo        # todo | in-progress | done | revised
---

# 46. Metrics / Monitoring System

**Tests:** Time-series DB, ingestion, downsampling, alerting
**Also covers:** Datadog, Prometheus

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
