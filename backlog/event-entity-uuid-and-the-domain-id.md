---
backlog_item_uuid: e94525fb-c2de-4cbf-a36b-85c4d0f27e70
backlog_item_slug: event-entity-uuid-and-the-domain-id
title: "Whether an event's entity_uuid replaces or sits beside the domain id"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session designing a product in a workspace, 2026-12-09"
trigger: "The next design that publishes an event about an entity"
concerns: [vocabulary]
related_records:
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
---

# Whether an event's entity_uuid replaces or sits beside the domain id

## What

The event payload floor (the `events-and-messaging` module's pattern, `standard-modules/technology/general/events-and-messaging/patterns/data-shape/event-payload-floor.md` in `convergence-engine-standards`) recommends an `entity_uuid`: the identifier of the entity the event concerns. A design's events already carry that entity's domain identifier under its own name (for example `order_uuid`). The floor does not say whether `entity_uuid` replaces the domain id, or sits beside it with the same value. The first design to use the floor carried both. Category: gap.

## Why It Matters

Two designers choose differently, so consumers of different services read the entity from different fields. Carrying both doubles a value that can drift if one is ever set from the wrong source.

## Context to Resume

- **The rule's owner** is the `events-and-messaging` module; a change to the floor is made there, behind its Decision, and this engine follows the version it pins. This item holds the question for this engine until then.
- Options:
  1. `entity_uuid` replaces the domain id in the payload; the event type names what kind of entity it is.
  2. Both are carried; `entity_uuid` is generic routing data and the domain id is the contract field, and a check proves they are equal.
  3. The floor names the field after the entity (`{entity}_uuid`) and drops the generic name.
- **Defined target:** the floor, or this engine's `guideline:data-contracts-and-validation`, states which option holds, and the design guidance for events cites it.
- **Known gap meanwhile:** a design carries both fields with the same value and says so in its events part; a consumer reads the domain id.

## Intended Shape

A ruling put to the module's owners, recorded in the floor's Decision; this engine's guidance then cites the floor.
