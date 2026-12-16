---
id: "20"
title: Google Docs (collaborative editing)
category: media_and_content
tier: 2
concepts: [real_time_systems, distributed_theory, data_modelling, replication, apis_and_communication]
status: todo        # todo | in-progress | done | revised
---

# 20. Google Docs (collaborative editing)

**Tests:** OT vs CRDT, real-time sync, versioning
**Also covers:** Notion, Figma multiplayer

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
