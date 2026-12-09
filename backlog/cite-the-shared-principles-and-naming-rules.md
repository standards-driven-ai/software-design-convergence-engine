---
backlog_item_uuid: 5404b460-ac91-4d77-907d-a083f93c2830
backlog_item_slug: cite-the-shared-principles-and-naming-rules
title: "Cite the shared principles and naming rules in place of design's restatements"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [debt]
discovered_on: 2026-12-09
discovered_by: "A Software Design session, 2026-12-09"
trigger: "The principles, design-principles and naming-rules standard modules are released and this engine selects them"
concerns: [standards-packages]
related_records:
  - {record_kind: guideline, record_uuid: 53089c73-9b7c-4041-a48e-213ffd09073f, record_title: "Design Principles"}
  - {record_kind: guideline, record_uuid: 8cb7d5e0-a5d0-4a76-a970-39c1e67c7c77, record_title: "Interfaces and Naming"}
---

# Cite the shared principles and naming rules in place of design's restatements

## What

Replace the restatements in `guideline:design-principles` and `guideline:interfaces-and-naming` § Naming with citations of the shared standard modules that hold the same rules. Category: debt.

## Why It Matters

Nearly every bullet restates a principle or naming rule already written once in the standards repository; three copies (here, the implementation engine and the shared module) drift apart.

## Context to Resume

- From the maintainer's rulings of 2026-12-09 applied in `decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns`.
- The shared homes: the general principles standard module (for example build-for-confirmed-needs, defer-with-a-recorded-trigger, check-before-inventing, share-what-changes-together), the technology design-principles standard module (for example responsibility-is-the-unit-of-separation, vendor-independence, validate-once-at-the-boundary) and the general naming-rules standard module.
- Not done now: no release of these modules exists and this engine selects none, so they cannot be cited (the kernel's `guideline:standard-modules` § Releases).
- Keep the headings other records cite: § DRY of intent, § Vendor independence, § YAGNI with intent capture, § Explicit interfaces.

## Intended Shape

Each restated bullet replaced by its principle or naming-rule citation; only what is design-specific stays, raised to the ratifier where no shared standard holds it.
