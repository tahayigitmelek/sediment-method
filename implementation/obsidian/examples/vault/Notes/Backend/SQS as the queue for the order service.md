---
type: decision
status: settled
origin: human_generated
up:
  - "[[Backend MOC]]"
tags: [aws]
source: "[[order-load-test-results.csv]]"
created: 2026-12-02
---

# SQS as the queue for the order service

## Context

order service needs to hand orders to fulfilment. ~200 msg/s peak. team has no Kafka experience.

## Decision

SQS standard queue + DLQ after 5 receives.

## Options considered

- Kafka: replay is nice, but we would run a cluster for 200 msg/s.
- RabbitMQ: fine, but another thing to operate.

## Consequences

at-least-once delivery → consumers must be idempotent. Load test: [[order-load-test-results.csv]]
