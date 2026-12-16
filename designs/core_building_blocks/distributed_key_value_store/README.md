---
id: "04"
title: Distributed Key-Value Store (DynamoDB / Cassandra)
category: core_building_blocks
tier: 1
concepts: [partitioning_sharding, replication, distributed_theory, nosql_systems, probabilistic_data_structures, storage_engines]
status: todo        # todo | in-progress | done | revised
---

# 04. Distributed Key-Value Store (DynamoDB / Cassandra)

**Tests:** Partitioning, quorum, vector clocks, gossip, Merkle trees, hinted handoff
**Also covers:** Riak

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
