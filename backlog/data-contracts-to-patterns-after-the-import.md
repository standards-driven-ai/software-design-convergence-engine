---
backlog_item_uuid: 2a5a4b21-51ae-44de-9e79-cb5a16626473
backlog_item_slug: data-contracts-to-patterns-after-the-import
title: "Split data-contracts-and-validation into patterns and citations after the app standards import merges"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "A Software Design session, 2026-12-09"
trigger: "The app standards import merges, and the http-apis and events-and-messaging standard modules are released for this engine to select"
concerns: [standards-packages]
related_records:
  - {record_kind: guideline, record_uuid: 9022c13c-4412-4bc8-9104-3262bd1ad27c, record_title: "Data, Contracts and Validation"}
---

# Split data-contracts-and-validation into patterns and citations after the app standards import merges

## What

Split `guideline:data-contracts-and-validation` into the patterns it names and citations of shared standards, once the staged app standards import, which changes that guideline, has merged. Category: improvement.

## Why It Matters

The guideline names "one documented error envelope" and never states it, and states what an event payload carries and how an event is named only as prose rules, not as shapes with fields. Every design re-derives them, and two designs differ.

## Context to Resume

- Where the import is: The import is staged, uncommitted, in this repository's worktree on branch `standards/app-standards-import` (with companion imports on branches of the same name in convergence-engine-standards and software-implementation-convergence-engine); it has no pull request yet.
- From the maintainer's rulings of 2026-12-09 applied in `decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns`; deferred because the import changes this guideline and merges first.
- The staged standards import writes the shapes in shared standard modules: the http-apis standard module's error block and response envelope patterns (the error envelope, with its registries of error types, error detail codes and HTTP status codes), and the events-and-messaging standard module's event payload floor, event name cardinality and event source names patterns (the payload and the name). Design cites them rather than writing its own `error-envelope`, `domain-event-payload` or `domain-event-name`.
- The validation order is the design-principles standard module's principle one-order-of-validation, revised by the import to report every failure it can.
- Still unstated after the import: an idempotency key on an unsafe request, a cursor page, a schema-version header on a persisted file, a decimal value on the wire.

## Intended Shape

- This engine selects http-apis and events-and-messaging, and the guideline cites their patterns where it now names the shapes.
- The validation-order bullet cites the principle.
- A pattern for each shape still unstated, or a backlog item for each that waits.
