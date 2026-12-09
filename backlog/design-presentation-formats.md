---
backlog_item_uuid: f825b52b-0540-4d05-8121-ff640a8de04f
backlog_item_slug: design-presentation-formats
title: "Decide which presentation formats a technical design requires"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "A Software Design session, 2026-11-27"
trigger: "The first technical design is drafted, or the shared technical-design definition is written"
concerns: [documentation]
related_records:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: backlog_item, record_uuid: 02d5c672-ce63-47ab-b7f4-e29d705e852b, record_title: "Carry out the rule-based design checks in code"}
---

# Decide which presentation formats a technical design requires

## What

Which presentation formats a technical design requires, for example a call-graph table, a diagram, or both. Category: gap.

## Why It Matters

Two designers could present the same responsibility inventory and call graph differently, which makes C11 (precision, `decision:2026-11-27-design-checks`) harder to compare and the design harder to review.

## Context to Resume

- Raised as an open question in the review of the first standards (2026-11-27). It does not block the first standards, ratified 2026-11-30.
- Related: `decision:2026-11-27-what-design-produces` (what a design holds) and `backlog:mechanize-design-checks` (a machine-readable format the tool needs).

## Intended Shape

A required format per part of `decision:2026-11-27-what-design-produces` that needs one, with any rendering derived from a single machine-readable source.
