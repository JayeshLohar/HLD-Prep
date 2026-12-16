---
id: "13"
title: Search Autocomplete (Typeahead)
category: social_and_communication
tier: 1
concepts: [probabilistic_data_structures, caching, search_systems, batch_stream_processing, scalability_patterns]
status: todo        # todo | in-progress | done | revised
---

# 13. Search Autocomplete (Typeahead)

**Tests:** Trie, top-K suggestions, prefix caching, offline aggregation
**Also covers:** Google suggestions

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
