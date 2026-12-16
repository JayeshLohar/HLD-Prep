---
id: "26"
title: Food Delivery (Swiggy / Zomato)
category: location_based
tier: 1
concepts: [geospatial, messaging_event_driven, search_systems, distributed_transactions, data_modelling, real_time_systems]
status: todo        # todo | in-progress | done | revised
---

# 26. Food Delivery (Swiggy / Zomato)

**Tests:** Order lifecycle, delivery-partner assignment, ETA, restaurant search
**Also covers:** Zepto, Blinkit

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
