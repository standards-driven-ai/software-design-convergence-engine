---
backlog_item_uuid: 7c87d15e-4f44-472d-be1c-246379054582
backlog_item_slug: mutation-check-of-test-lists-before-code-exists
title: "Checking a design's test lists by mutation before any code exists"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session designing a product in a workspace, 2026-12-09"
trigger: "The next technical design offered for ratification"
concerns: [guardrails]
related_records:
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Checking a design's test lists by mutation before any code exists

## What

`guideline:technical-design` § Test cases item 5 says a design's test list is checked by mutation before the design is ratified. Mutation testing mutates code and runs the tests against it. When a design is offered for ratification, neither the code nor the tests exist, so the rule cannot be met as written. Category: gap.

## Why It Matters

A rule that cannot be met is either skipped silently or blocks every ratification. The first design offered reported it as not met; the next may not.

## Context to Resume

- `decision:2026-12-08-test-cases-are-derived-from-case-sets` sets up the case sets; `guideline:technical-design` § Test cases item 5 adds the mutation check.
- `backlog:test-case-procedures-after-the-import` will turn § Test cases into patterns and renumber its items; whichever lands second updates the other's item numbers.
- Options:
  1. Move the check to after implementation: a design is ratified on its derived cases, and implementation's mutation run reports surviving mutants back as design gaps (`guideline:technical-design` § Test cases item 7 already sends gaps back).
  2. Check the list against a reference implementation written only to test the list, before ratification.
  3. Ratify in two steps: the design first, its test list once implementation's mutation run has been triaged.
- **Defined target:** item 5 states when the mutation check runs relative to ratification, who runs it, and how its survivors reach the design; `guideline:design-checks` lists it at that point.
- **Known gap meanwhile:** item 5 cannot pass before code exists, so it is a failing check (`guideline:design-checks` § Failing checks): a design is not offered as passing it, and the unmet check goes to the ratifier with the design.

## Intended Shape

A revision of item 5, backed by a Decision, that names a point in the flow where code exists.
