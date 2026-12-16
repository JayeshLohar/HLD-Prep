---
id: "19"
title: Google Drive / Dropbox
category: media_and_content
tier: 1
concepts: [storage_systems, data_modelling, distributed_theory, messaging_event_driven, security, replication]
status: todo        # todo | in-progress | done | revised
---

# 19. Google Drive / Dropbox

**Tests:** Chunking, dedup, sync, conflict resolution, metadata DB
**Also covers:** OneDrive, iCloud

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
