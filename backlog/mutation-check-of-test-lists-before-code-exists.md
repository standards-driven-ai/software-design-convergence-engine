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

A rule that cannot be met is either skipped silently or blocks every ratification.

## Context to Resume

- `decision:2026-12-08-test-cases-are-derived-from-case-sets` sets up the case sets; `guideline:technical-design` § Test cases item 5 adds the mutation check.
- `backlog:test-case-procedures-after-the-import` will turn § Test cases into patterns and renumber its items; whichever lands second updates the other's item numbers.
- **Ruled by the maintainer (2026-12-15), in the steward request that recorded this item:** the mutation check runs at implementation time, once code and tests exist. Its survivors may lead implementation to add tests, and may send missing cases back to the design (as `guideline:technical-design` § Test cases item 7 already sends gaps back). A design is ratified on its derived cases.
- **Defined target:** item 5 says the check runs at implementation time, that implementation runs it, and how a survivor becomes a new test or a case sent back to the design; `guideline:design-checks` no longer lists it among the checks a design passes before ratification; the revision is backed by a Decision.
- **Known gap meanwhile:** item 5 as written still asks for the check before ratification. Until it is revised, a design offered for ratification states that item 5 is deferred to implementation under this ruling, and the ratifier sees that statement with the design.

## Intended Shape

A revision of item 5, backed by a Decision, that moves the check to implementation time.
