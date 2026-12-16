---
id: "41"
title: Online Judge (LeetCode / Codeforces)
category: developer_platforms
tier: 1
concepts: [messaging_event_driven, security, scalability_patterns, reliability_resilience, caching]
status: todo        # todo | in-progress | done | revised
---

# 41. Online Judge (LeetCode / Codeforces)

**Tests:** Sandboxed code execution, submission queue, autoscaling workers, contests and leaderboard
**Also covers:** HackerRank, online code runner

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
