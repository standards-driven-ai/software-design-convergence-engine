---
backlog_item_uuid: 22aa384e-81f1-4a54-8c3b-aa3b3433446a
backlog_item_slug: carry-forward-proven-engineering-practices
title: "Carry forward proven agentic engineering practices into these standards"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "A Software Design session, 2026-11-27"
trigger: "The first ratified technical design, or a request for one of these practices"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: b5fd20a5-193c-4eb4-b9c4-388072bca904, record_title: "Software Design's side of its boundaries"}
  - {record_kind: decision, record_uuid: f4b89f54-64ec-4117-8323-3c816bca766c, record_title: "Designs separate responsibilities by owner, share by intent, and build only what a confirmed need requires"}
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: backlog_item, record_uuid: 36ba165e-4dfa-47da-b68b-3c8bc90b9823, record_title: "Define responsibilities at each layer they are needed"}
---

# Carry forward proven agentic engineering practices into these standards

## What

Practices proven in earlier agentic engineering work, to carry forward, stated generically. Category: idea.

1. Raise a hand when no pattern fits; the answer becomes a reusable pattern (in `decision:2026-11-27-design-principles` § Correct architecture and standards).
2. Use cases → responsibility types → design sections → generated unit and integration tests (partly drafted into `decision:2026-11-27-what-design-produces`; responsibility types are not yet a registry).
3. Migration patterns (expand-migrate-contract and others) defined once; guidelines choose among them; an instance is scheduled by filling in parameters; detailed definitions per variant and operational guardrails were the planned next step.
4. An engineering-effectiveness audit comparing requirements, approved designs, code, live systems and conversations, with checkpoints, classified findings and same-structure reports over time.
5. Standardized implementing agents with guardrails like the design system's, to stop drift between approved designs and code.
6. Model upgrades evaluated against pinned guardrails, comparing cost and quality.

## Why It Matters

Each was proven, or was the identified next gap, in months of production use.

## Context to Resume

- Harvest item `carry-forward-prior-agentic-engineering-practices` (direction). The evidence is personal and is not cited from this repository.
- Items 4–6 may fall outside this engine's boundary (`decision:2026-11-27-design-boundary`); check each before homing it here.

## Intended Shape

A registry of responsibility types, a migration-pattern standard, and a decision per remaining practice on whether it belongs here.
