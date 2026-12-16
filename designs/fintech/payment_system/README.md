---
id: "37"
title: Payment System (Razorpay / Stripe)
category: fintech
tier: 1
concepts: [distributed_transactions, transactions_concurrency_control, reliability_resilience, security, apis_and_communication, messaging_event_driven]
status: todo        # todo | in-progress | done | revised
---

# 37. Payment System (Razorpay / Stripe)

**Tests:** Idempotency, ledger, PSP integration, reconciliation, retries
**Also covers:** UPI flow, refunds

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
