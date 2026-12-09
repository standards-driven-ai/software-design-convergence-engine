---
backlog_item_uuid: d6c16bdf-da7c-4c0e-8e48-fad33b6682ea
backlog_item_slug: test-case-procedures-after-the-import
title: "Turn the technical design's test-case steps into patterns after the app standards import merges"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "A Software Design session, 2026-12-09"
trigger: "The app standards import merges"
concerns: [standards-packages]
related_records:
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
  - {record_kind: pattern, record_uuid: 66b80629-032f-404e-80da-17bff2dc737c, record_title: "The Parts of a Technical Design"}
---

# Turn the technical design's test-case steps into patterns after the app standards import merges

## What

Turn the step lists in `guideline:technical-design` § Test cases into patterns, and drop the items the import's case sets supersede, once the staged app standards import has merged. Category: improvement.

## Why It Matters

Items 4, 5 and 8 are applied as stated: a test's name from its case id, the triage of a surviving mutant, and the merge of blind-authored cases. As patterns they can be checked, and the implementation engine's testing guideline can cite the same triage.

## Context to Resume

- Where the import is: The import is staged, uncommitted, in this repository's worktree on branch `standards/app-standards-import` (with companion imports on branches of the same name in convergence-engine-standards and software-implementation-convergence-engine); it has no pull request yet.
- From the maintainer's rulings of 2026-12-09 applied in `decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns`; deferred because the import's test-specifications guideline cites items 4 and 7 of that section by number, so renumbering it before the import merges would break those citations.
- Items 1–3 are superseded by the import's case-set patterns and its deriving-required-test-cases procedure.
- `pattern:technical-design-parts` (changed by the import) § Shape, part 25 cites `guideline:stack-selection` § The Record a Selection Leaves, which now only points back to part 25; part 25 may cite the stack-selection patterns directly instead.

## Intended Shape

A `test-case-id` naming-format pattern and `mutation-survivor-triage` and `blind-case-merge` repeatable-procedure patterns, cited from § Test cases with citations of the item numbers updated in the same change.
