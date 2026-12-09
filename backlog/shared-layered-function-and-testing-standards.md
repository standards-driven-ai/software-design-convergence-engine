---
backlog_item_uuid: a6799197-41bc-4061-9d0a-648dfc750c0d
backlog_item_slug: shared-layered-function-and-testing-standards
title: "Shared, selectable layered-function and testing-practice standards"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-12-04
discovered_by: "A Software Design session, 2026-12-04"
trigger: "The ruling on how the standards repository is organized"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
  - {record_kind: decision, record_uuid: e963fbb9-7b40-4265-a7e5-bb5ee057f057, record_title: "Every design decomposes into atomic, composed and use-case functions behind a thin entry shell"}
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: registry, record_uuid: b650eb32-11e7-4a95-87fb-3f45d883e4b3, record_title: "Function Layers"}
---

# Shared, selectable layered-function and testing-practice standards

## What

Two standards this engine holds are shared between engines, and are to move to the standards repository once its layout is ruled:

- **The layered-function standard**: the layer vocabulary (`registry:function-layers`), and the rules over it, when a responsibility is split out included (`decision:2026-11-27-layered-function-architecture`). The implementation side needs it too (answered 2026-12-01), so it is to be shared.
- **The testing practice**: the whole approach to testing, including coverage and mutation testing (ruled 2026-12-04). Here that is the coverage line of `decision:2026-11-27-layered-function-architecture`, § Test cases of `decision:2026-11-27-what-design-produces`, and the test-specification checks of `decision:2026-11-27-design-checks` (C3, C7).

**Target.** Each published once in the standards repository and selected by this engine. This engine keeps only what is design's own, written to cite the shared standards rather than restate them.

**Gap meanwhile.** This engine's copy and the implementation side's copy are separate, so a ruling applied on one side is not seen on the other unless someone carries it over.

## Why It Matters

A design and the code built from it could otherwise be judged against different layer rules or different testing practices, and every ruling on them is applied twice.

## Context to Resume

The question was raised on the implementation side (its question 12 of the first standards' open questions) and answered there on 2026-12-01 for the layered-function standard; the ruling of 2026-12-04 added the testing practice. Nothing moves now: the standards repository's organization is under consideration, and that ruling decides where the shared standards live and how an engine extends them.

## Intended Shape

Both standards published and selected by this engine; the Decisions that hold them here edited to cite the shared standards; `registry:function-layers` replaced by the shared vocabulary, or citing it.
