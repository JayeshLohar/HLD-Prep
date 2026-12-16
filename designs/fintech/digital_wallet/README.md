---
id: "38"
title: Digital Wallet (Paytm / PhonePe)
category: fintech
tier: 2
concepts: [distributed_transactions, transactions_concurrency_control, data_modelling, security, reliability_resilience]
status: todo        # todo | in-progress | done | revised
---

# 38. Digital Wallet (Paytm / PhonePe)

**Tests:** Double-entry ledger, Saga, balance consistency
**Also covers:** Bank transfers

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
