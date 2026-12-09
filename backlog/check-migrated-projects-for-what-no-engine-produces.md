---
backlog_item_uuid: a57c95a7-d5c5-479c-8159-1296ea56d804
backlog_item_slug: check-migrated-projects-for-what-no-engine-produces
title: "When a project moves onto the engines, check it for anything no engine would produce"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-11-28
discovered_by: "A Software Design session, 2026-11-28"
trigger: "An existing app or content site is migrated onto the software engines"
concerns: [repository-structure]
related_records:
  - {record_kind: backlog_item, record_uuid: 36ba165e-4dfa-47da-b68b-3c8bc90b9823, record_title: "Define responsibilities at each layer they are needed"}
---

# When a project moves onto the engines, check it for anything no engine would produce

## What

When an existing app or content site is moved onto the software engines, check it for anything an engine would not produce today. Where something is found, run a consideration on adding it to the engines. Category: idea.

## Why It Matters

The engines should handle the full process. A migrated project that holds work no engine produces shows a gap in the engines' standards.

## Context to Resume

- Applies to the Software Design and Software Implementation engines, for each app or content site moved onto them.
- Code in a migrated project that is not well formed need not become a type to replicate (`backlog:define-responsibilities`).

## Intended Shape

A step in the migration of each project: list what the project holds, mark what an engine would produce, and raise a consideration for each remainder.
