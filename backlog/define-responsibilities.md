---
backlog_item_uuid: 36ba165e-4dfa-47da-b68b-3c8bc90b9823
backlog_item_slug: define-responsibilities
title: "Define responsibilities at each layer they are needed"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "A Software Design session, 2026-11-27"
trigger: "The consideration of a registry of responsibility types concludes"
concerns: [vocabulary]
related_records:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary"}
  - {record_kind: decision, record_uuid: 2fefa4a4-da93-4d90-91af-c91c571e8263, record_title: "Interfaces name every input, and names describe themselves"}
  - {record_kind: decision, record_uuid: e963fbb9-7b40-4265-a7e5-bb5ee057f057, record_title: "Every design decomposes into atomic, composed and use-case functions behind a thin entry shell"}
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: decision, record_uuid: ab372859-1720-4ed0-9397-d1b352de82de, record_title: "Working principle: a design lists every step that carries behaviour as a typed line, expanded by type definitions"}
  - {record_kind: backlog_item, record_uuid: 22aa384e-81f1-4a54-8c3b-aa3b3433446a, record_title: "Carry forward proven agentic engineering practices into these standards"}
  - {record_kind: backlog_item, record_uuid: a57c95a7-d5c5-479c-8159-1296ea56d804, record_title: "When a project moves onto the engines, check it for anything no engine would produce"}
  - {record_kind: guideline, record_uuid: 7a4bee62-5750-435a-a4e8-7a6079d49acd, record_title: "Layered Functions"}
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---

# Define responsibilities at each layer they are needed

## What

Define the responsibilities a design uses, at each layer they are needed. Category: gap. A consideration of a registry of responsibility types is underway (2026-11-28); this item follows its outcome and does not design the registry.

## Why It Matters

Use cases map to a design through responsibilities, and responsibilities anchor the function inventory and call graph (`decision:2026-11-27-layered-function-architecture`). Until they are defined, two designers can still name and split the same work differently. Responsibilities plus an adaptation and a stack adapter per language also let one language be swapped for another that has them (`decision:2026-11-27-layered-function-architecture` § Language variance).

## Context to Resume

- Review of the first standards (2026-11-27): responsibilities, not use cases or feature elements, determine code organization.
- `backlog:carry-forward-proven-engineering-practices` item 2 (responsibility types, not yet a registry).
- Engine specifics were not planned for the first-standards session.
- Answers of 2026-11-28, for the consideration to take in:
  - A design specifies responsibilities, not function names or parameters, which could shift by language.
  - Responsibilities are drawn from a registry of responsibility types, running from high level, such as orchestration, to low level, such as writing to stdout. Each type takes parameters, so the full range of cases is expressed.
  - Factories' designs cover cross-cutting responsibilities once.
  - The design lists language-neutral test cases with every detail needed for a convergent implementation; a test added to fix a bug is added to this list.
  - The design makes the decisions; implementation fulfils them with variances appropriate to each implementation option.
- Recorded in `decision:2026-11-27-what-design-produces` (parts 2, 3 and 12) and `decision:2026-11-27-layered-function-architecture`.
- The second responsibilities pass reported on 2026-12-02, and its Decisions were approved as recommended (2026-12-04). The direction is the working principle `decision:2026-12-04-complete-typed-steps-expanded-by-design`; settled with it, each in the Decision it amends: generic operations, one responsibility to test and the per-language names in `decision:2026-11-27-layered-function-architecture`; language-neutral ids in `decision:2026-11-27-interfaces-and-naming`; who decides, the feedback path and test cases as data in `decision:2026-11-27-what-design-produces`; the presence of a request field in `decision:2026-11-27-data-contracts-and-validation`.
- The third pass. Its test-case changes are adopted in `guideline:technical-design` § Test cases; the generic-unit rule is a working rule in `guideline:function-layers` § Generic operations and named rules, with four kinds of step left open there for the trials.
- Waiting for the trials (report § 6, run separately): the fields of a type definition, the expansion mechanism and its tooling, the syntax of responsibility lines and of the generated view, the case-data form and template slots, the type bank beyond service code, how obligations attach to roles, and the work-order diff.
- Next for the types: a pass at the types missing for the content site's code, then experiments with them, without taking the site or an existing app as what success looks like, since neither has a technical design of the kind generated here nor was built with a convergence engine. Stack-specific types stay apart, so a project's selectable standards relate only to relevant types. Code there that is not well formed need not become a type to replicate, though it may where that seems worthwhile.
- The next evaluation compares tests generated without types and criteria with tests generated with them: whether narrowing test cases removes redundant cases without losing behavioural coverage, so the change is a strict improvement or the approach is adapted to keep quality high; unneeded changes are measured too.

## Intended Shape

The registry of responsibility types the trials settle: each type's parameters, its products and their layers, its id rule and case templates, and the adaptation and stack adapter each language needs.
