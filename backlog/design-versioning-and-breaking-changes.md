---
backlog_item_uuid: c4d3552c-3498-41c8-bf73-a912871abd7e
backlog_item_slug: design-versioning-and-breaking-changes
title: "Decide how a system design versions itself and what change is breaking"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "A Software Design session, 2026-11-27"
trigger: "A ratified technical design is changed after implementation has built against it"
concerns: [change-control]
related_records:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary"}
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
---

# Decide how a system design versions itself and what change is breaking

## What

How a technical design of the overall system versions itself, and which changes to it are breaking for those building against it. Category: gap.

## Why It Matters

A design describes the system as a whole and each use case builds into it (`decision:2026-11-27-what-design-produces`). Without a versioning rule, whoever implements cannot tell which revision a build targets, or whether a revision forces rework.

## Context to Resume

- Raised as open questions in the review of the first standards (2026-11-27); still open after the answers of 2026-11-28. It does not block the first standards, ratified 2026-11-30.
- Whoever implements works out the change from the current state to the designed one, with the overall design available (`decision:2026-11-27-what-design-produces`).
- The HTTP contract rule already versions a contract in its path only on breaking changes (`decision:2026-11-27-data-contracts-and-validation`); a design-level rule may differ.

## Intended Shape

A Decision stating the design's version scheme and a test for a breaking change, with the options put forward for ratification.
