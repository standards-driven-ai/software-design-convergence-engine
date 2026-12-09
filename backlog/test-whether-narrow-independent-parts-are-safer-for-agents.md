---
backlog_item_uuid: 629636c0-fa1b-4007-ad75-b7e49a855934
backlog_item_slug: test-whether-narrow-independent-parts-are-safer-for-agents
title: "Test whether agents change narrowly constrained, independent parts of a system more safely"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-12-08
discovered_by: "A Software Design session, 2026-12-08"
trigger: "A layer standard's default would turn on the hypothesis"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
---

# Test whether agents change narrowly constrained, independent parts of a system more safely

## What

Test a general design hypothesis: agents work more safely on loosely coupled, narrowly constrained, single-responsibility, independent parts of a system. Category: idea.

## Why It Matters

Data defined once and shared by many consumers means one change can affect many use cases and cascade through them. Data owned by each service, with only the fields it needs copied to it asynchronously (seconds of lag), keeps each change within a few use cases and a context small enough for an agent to hold. If the hypothesis holds, it is a reason in any layer standard whose options differ in how much they couple a system's parts; it is not a claim about one store.

## Context to Resume

- Untested. The experiments behind `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` measured design defects, not the reach of a change.
- Tested only when a default turns on it (that Decision, its options on the hypothesis): the cost is days of agent time.

## Intended Shape

A product of at least two services, designed and then extended by agents in two shapes: shared data defined once, and data owned per service with only the needed fields copied asynchronously; each with and without the relevant modelling standards. Counted: the use cases each change touches, cross-service reads and writes, the context each change needed, and defects. The result is written into the layer standard whose default turned on it.
