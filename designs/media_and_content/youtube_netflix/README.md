---
id: "18"
title: YouTube / Netflix
category: media_and_content
tier: 1
concepts: [media_handling, storage_systems, proxies_load_balancing_cdn, messaging_event_driven, batch_stream_processing, search_systems]
status: todo        # todo | in-progress | done | revised
---

# 18. YouTube / Netflix

**Tests:** Upload pipeline, transcoding, adaptive bitrate streaming, CDN
**Also covers:** Hotstar, Prime Video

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
