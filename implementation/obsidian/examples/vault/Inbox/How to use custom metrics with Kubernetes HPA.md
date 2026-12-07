---
type: concept
status: raw
origin: human_generated
up: []
related: []
aliases: []
tags: [kubernetes]
source: ""
created: 2026-12-05
---

# How to use custom metrics with Kubernetes HPA

## Why I am curious

we scale the order consumer on CPU but the real signal is queue length.

## Questions

- [x] can HPA read a metric that is not CPU/memory?
- [ ] where does the metric come from: prometheus adapter or KEDA?

## Findings

HPA v2 supports `type: Pods`, `Object` and `External` metrics. something has to serve the custom/external metrics API, e.g. prometheus-adapter.

## Sources

- https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/

## Open items

- KEDA vs prometheus-adapter for SQS queue length?
