---
id: "01"
title: URL Shortener (TinyURL / bit.ly)
category: core_building_blocks
tier: 1
concepts: [estimation, apis_and_communication, caching, database_fundamentals, partitioning_sharding]
status: todo        # todo | in-progress | done | revised
---

# 01. URL Shortener (TinyURL / bit.ly)

**Tests:** ID generation, base62, read-heavy caching, redirects (301 vs 302), analytics
**Also covers:** Pastebin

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
