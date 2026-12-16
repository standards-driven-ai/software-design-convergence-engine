---
backlog_item_uuid: 5a956cee-f97b-4526-95a9-a5bad9deb7a1
backlog_item_slug: flag-a-use-case-that-moved-during-design
title: "Flag a use case that changed after the design read it"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session designing a product in a workspace, 2026-12-09"
trigger: "The next design whose use cases are still changing while it is written, or the citation version form is ruled"
concerns: [sourcing, guardrails]
related_records:
  - {record_kind: guideline, record_uuid: 57d55eb8-6170-4b45-94ae-a8dd24bfde3d, record_title: "Design's Boundaries and Intake"}
  - {record_kind: decision, record_uuid: 4f2070d7-d1b0-436f-9630-8da240928a15, record_title: "Design takes in a use case that meets its intake requirements, whoever made or supplied it"}
---

# Flag a use case that changed after the design read it

## What

A design cites each use case it realizes by its UUID and the merged commit it was read at, or, for a use case changed in the same request, by that request's Change (`guideline:boundaries-and-intake` § Intake requirements item 1). Item 1 does not cover a use case revised in a parallel request that has not merged. On the first product designed, the use cases were still being revised on their own branch while the design was written. The branch moved on, adding a use case and renumbering error flows, and nothing told the design session; a review guard noticed late. Category: gap.

## Why It Matters

A design built on a stale reading of its use cases is checked against the wrong criteria, and its traceability holds only for a version nobody will confirm. Found late, the fix is a re-pin and rework across many parts.

## Context to Resume

- **Depends on kernel work:** the maintainer's statement in steward request `01a27cc1-6a21-72aa-b14b-cdf3a0253245` (2026-12-15) rules that relationships to living records carry the version applied, and that the context tool, following one, returns the text at the cited version, the current text, the diff and the Changes between them; the form of the version cited is still to be ruled. None of this is yet in a kernel record. Once built, it makes a moved use case detectable.
- **Defined target:** item 1 says how a design cites a use case still being revised in a parallel request, and before a design is offered, and at each battery run, every use case it cites is compared with that use case's current text; a difference is a finding that names each changed part, and the design is re-cited and re-checked before it goes on.
- **Known gap meanwhile:** nothing detects the move; a design built on an unmerged use case does not meet item 1, and its citation of that use case is a failing intake check put to the ratifier.

## Intended Shape

A step in `guideline:boundaries-and-intake` (or `guideline:design-checks`), backed by a Decision, and a rule-based check once the kernel's citation version form and context tool exist.
