---
id: "05"
title: Unique ID Generator (Snowflake)
category: core_building_blocks
tier: 2
concepts: [distributed_theory, partitioning_sharding, scalability_patterns, database_fundamentals]
status: todo        # todo | in-progress | done | revised
---

# 05. Unique ID Generator (Snowflake)

**Tests:** Clock skew, coordination-free IDs, ordering
**Also covers:** Ticket server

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
