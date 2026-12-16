---
id: "39"
title: Stock Exchange / Trading Platform
category: fintech
tier: 2
concepts: [real_time_systems, distributed_theory, reliability_resilience, replication, messaging_event_driven]
status: todo        # todo | in-progress | done | revised
---

# 39. Stock Exchange / Trading Platform

**Tests:** Order matching engine, low latency, sequencing, market data fan-out
**Also covers:** Zerodha, Robinhood, crypto exchange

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
