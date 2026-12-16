---
id: "10"
title: Instagram (photo sharing)
category: social_and_communication
tier: 1
concepts: [storage_systems, media_handling, proxies_load_balancing_cdn, caching, scalability_patterns, messaging_event_driven]
status: todo        # todo | in-progress | done | revised
---

# 10. Instagram (photo sharing)

**Tests:** Blob storage, CDN, feed generation, image processing
**Also covers:** Pinterest, Flickr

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
