---
id: "42"
title: Code Deployment / CI-CD System
category: developer_platforms
tier: 3
concepts: [deployment_infrastructure, messaging_event_driven, storage_systems, scalability_patterns]
status: todo        # todo | in-progress | done | revised
---

# 42. Code Deployment / CI-CD System

**Tests:** Build pipelines, artifact storage, rollout strategies
**Also covers:** Jenkins, GitHub Actions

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
