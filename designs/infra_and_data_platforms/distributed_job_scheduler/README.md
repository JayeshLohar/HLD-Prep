---
id: "45"
title: Distributed Job Scheduler
category: infra_and_data_platforms
tier: 1
concepts: [consensus_coordination, messaging_event_driven, reliability_resilience, distributed_transactions, data_modelling]
status: todo        # todo | in-progress | done | revised
---

# 45. Distributed Job Scheduler

**Tests:** Cron at scale, leader election, exactly-once execution, retries
**Also covers:** Airflow, delayed jobs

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
