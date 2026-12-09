---
backlog_item_uuid: 68238111-5488-443a-9780-42b43dfe79dd
backlog_item_slug: function-layers-to-patterns-after-the-import
title: "Split function-layers into a registry, interfaces and decompositions after the app standards import merges"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "A Software Design session, 2026-12-09"
trigger: "The app standards import merges"
concerns: [standards-packages]
related_records:
  - {record_kind: guideline, record_uuid: 7a4bee62-5750-435a-a4e8-7a6079d49acd, record_title: "Layered Functions"}
  - {record_kind: registry, record_uuid: b650eb32-11e7-4a95-87fb-3f45d883e4b3, record_title: "Function Layers"}
---

# Split function-layers into a registry, interfaces and decompositions after the app standards import merges

## What

Split `guideline:function-layers` into interface patterns and worked decompositions, once the staged app standards import, which changes that guideline, has merged. Category: improvement.

## Why It Matters

The worked examples are shapes an implementer copies, and the per-layer definitions in § Layers and § Generic operations and named rules repeat what `registry:function-layers` holds per value, with a further copy in the implementation engine's layered-functions guideline; stated as patterns and a registry, each has one home and can be checked.

## Context to Resume

- Where the import is: The import is staged, uncommitted, in this repository's worktree on branch `standards/app-standards-import` (with companion imports on branches of the same name in convergence-engine-standards and software-implementation-convergence-engine); it has no pull request yet.
- From the maintainer's rulings of 2026-12-09 applied in `decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns`; deferred because the import changes this guideline and merges first.
- The worked examples (validating input, batch-getting items, a referenced record exists, a field against a limit) want a `decomposition` pattern type, not yet registered; until then `interface`.
- The entry shell and the package wrapper are shared with the implementation engine's layered-functions guideline; their home (here or a shared standard module) follows `backlog:shared-layered-function-and-testing-standards`.
- Coverage by layer is superseded by the import's case sets.

## Intended Shape

`registry:function-layers` is the one home of each layer's definition; `entry-shell` and `package-wrapper` interface patterns; one decomposition per worked example; the guideline keeps the DAG rule, one responsibility to test, the generic-versus-named working rule, managers and purity.
