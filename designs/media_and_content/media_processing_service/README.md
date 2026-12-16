---
id: "24"
title: Image / Media Processing Service
category: media_and_content
tier: 3
concepts: [media_handling, messaging_event_driven, storage_systems, caching, scalability_patterns]
status: todo        # todo | in-progress | done | revised
---

# 24. Image / Media Processing Service

**Tests:** Async pipelines, on-the-fly resizing, caching
**Also covers:** Thumbnail service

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
