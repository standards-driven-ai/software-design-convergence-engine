---
backlog_item_uuid: 87790dd6-418c-4822-b16d-6a0bf357bd65
backlog_item_slug: security-responsibilities-from-threats
title: "Security responsibilities arising from threats"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-04
discovered_by: "A Software Design session, 2026-12-04"
trigger: "A security engine, or threat modelling, is planned for designs"
concerns: [vocabulary]
related_records:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
  - {record_kind: decision, record_uuid: e963fbb9-7b40-4265-a7e5-bb5ee057f057, record_title: "Every design decomposes into atomic, composed and use-case functions behind a thin entry shell"}
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
---

# Security responsibilities arising from threats

## What

Responsibilities a design needs because of threats to the system, not because a use case's criteria ask for them: for example a control against an abuse case, or a check that limits what a compromised caller can do. Category: gap. No responsibility type, design part or check covers them today.

## Why It Matters

Responsibilities arising from use cases are traced to criteria (`decision:2026-11-27-design-checks`, C3); responsibilities arising from threats have no source to trace to, so a design can omit them and still pass its checks.

## Context to Resume

- Ruled 2026-12-01 that security responsibilities arising from threats are deferred to this item.
- The second responsibilities pass (2026-12-02): a future security engine could feed Design result kinds such as threats.
- Cross-cutting responsibilities, such as authentication, are designed once in the factories' designs (`decision:2026-11-27-layered-function-architecture`); threat-driven ones may follow the same route.

## Intended Shape

An input kind for threats that Design takes in alongside use cases, so each threat maps to responsibilities as a criterion does, and a check that every threat in scope traces to the responsibilities that answer it.
