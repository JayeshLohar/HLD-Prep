---
id: "44"
title: Distributed Message Queue (Kafka)
category: infra_and_data_platforms
tier: 1
concepts: [messaging_event_driven, replication, consensus_coordination, storage_engines, partitioning_sharding, distributed_theory]
status: todo        # todo | in-progress | done | revised
---

# 44. Distributed Message Queue (Kafka)

**Tests:** Partitions, replication, ISR, offsets, ordering, retention
**Also covers:** RabbitMQ, SQS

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
