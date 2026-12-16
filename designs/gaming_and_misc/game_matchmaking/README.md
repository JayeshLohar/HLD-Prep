---
id: "59"
title: Multiplayer Game Matchmaking
category: gaming_and_misc
tier: 3
concepts: [real_time_systems, messaging_event_driven, caching, scalability_patterns, geospatial]
status: todo        # todo | in-progress | done | revised
---

# 59. Multiplayer Game Matchmaking

**Tests:** Skill-based matching, lobbies, low-latency state
**Also covers:** PUBG, Valorant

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
