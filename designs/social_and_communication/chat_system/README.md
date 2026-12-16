---
id: "11"
title: Chat System (WhatsApp / Messenger)
category: social_and_communication
tier: 1
concepts: [real_time_systems, messaging_event_driven, nosql_systems, distributed_theory, partitioning_sharding, apis_and_communication]
status: todo        # todo | in-progress | done | revised
---

# 11. Chat System (WhatsApp / Messenger)

**Tests:** WebSockets, presence, message ordering, delivery receipts, group chat, offline sync
**Also covers:** Slack, Discord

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
