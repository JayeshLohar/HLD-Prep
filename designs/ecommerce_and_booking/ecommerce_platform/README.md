---
id: "30"
title: E-commerce Platform (Amazon / Flipkart)
category: ecommerce_and_booking
tier: 1
concepts: [architecture_styles, microservice_patterns, search_systems, distributed_transactions, system_level_concurrency, caching, data_modelling]
status: todo        # todo | in-progress | done | revised
---

# 30. E-commerce Platform (Amazon / Flipkart)

**Tests:** Catalog, search, cart, inventory, order service, microservices
**Also covers:** Myntra, Meesho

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
