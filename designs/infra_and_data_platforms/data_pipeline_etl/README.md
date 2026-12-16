---
id: "56"
title: Data Pipeline / ETL Platform
category: infra_and_data_platforms
tier: 3
concepts: [batch_stream_processing, messaging_event_driven, storage_systems, data_modelling, observability]
status: todo        # todo | in-progress | done | revised
---

# 56. Data Pipeline / ETL Platform

**Tests:** Batch vs stream, orchestration, schema evolution
**Also covers:** Data lake ingestion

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
