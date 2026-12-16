---
id: "21"
title: Live Streaming / Live Comments
category: media_and_content
tier: 2
concepts: [real_time_systems, media_handling, proxies_load_balancing_cdn, messaging_event_driven, scalability_patterns]
status: todo        # todo | in-progress | done | revised
---

# 21. Live Streaming / Live Comments

**Tests:** Low-latency fan-out, RTMP / HLS, comment broadcast
**Also covers:** Twitch, YouTube Live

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
