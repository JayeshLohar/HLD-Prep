---
id: "15"
title: Reddit / Quora / Stack Overflow
category: social_and_communication
tier: 3
concepts: [database_fundamentals, caching, data_modelling, scalability_patterns, search_systems]
status: todo        # todo | in-progress | done | revised
---

# 15. Reddit / Quora / Stack Overflow

**Tests:** Voting, ranking algorithms, nested comments
**Also covers:** Hacker News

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
