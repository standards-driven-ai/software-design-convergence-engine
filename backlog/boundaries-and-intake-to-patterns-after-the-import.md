---
backlog_item_uuid: ff713e50-534a-460b-923b-421312ff5310
backlog_item_slug: boundaries-and-intake-to-patterns-after-the-import
title: "Split boundaries-and-intake into an intake procedure after the app standards import merges"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "A Software Design session, 2026-12-09"
trigger: "The app standards import merges"
concerns: [standards-packages]
related_records:
  - {record_kind: guideline, record_uuid: 57d55eb8-6170-4b45-94ae-a8dd24bfde3d, record_title: "Design's Boundaries and Intake"}
---

# Split boundaries-and-intake into an intake procedure after the app standards import merges

## What

Split the intake steps of `guideline:boundaries-and-intake` into a `repeatable-procedure` pattern, once the staged app standards import, which changes that guideline, has merged. Category: improvement.

## Why It Matters

The intake order (check in a fixed order, stop at the first failure, return naming each miss, open questions for points left open) is applied as stated, yet sits in a guideline; a check cannot ask a closed question of it.

## Context to Resume

- Where the import is: The import is staged, uncommitted, in this repository's worktree on branch `standards/app-standards-import` (with companion imports on branches of the same name in convergence-engine-standards and software-implementation-convergence-engine); it has no pull request yet.
- From the maintainer's rulings of 2026-12-09 applied in `decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns`; deferred because the import changes this guideline and merges first.
- The intake requirements list (items 1–6) is a shape; it may instead be deleted once the shared use-case definition is pinned, as the guideline itself says.
- The engine-boundary statement (produces, takes in, owns, does not own) is a kernel candidate shared by every engine, not a design pattern.

## Intended Shape

A `use-case-intake` repeatable-procedure pattern, cited by a thinner guideline that keeps the ownership judgements.
