---
id: "12"
title: Notification System
category: social_and_communication
tier: 1
concepts: [messaging_event_driven, reliability_resilience, apis_and_communication, scalability_patterns, data_modelling]
status: todo        # todo | in-progress | done | revised
---

# 12. Notification System

**Tests:** Multi-channel (push / SMS / email), queues, retries, preferences, templates
**Also covers:** Alert system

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
