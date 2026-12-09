---
backlog_item_uuid: 6c53c084-92a9-4455-b1c4-6eb4164eae50
backlog_item_slug: stack-selection-as-a-selectable-module
title: "Release the stack-selection method as a selectable standards module"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-08
discovered_by: "A Software Design session, 2026-12-08"
trigger: "Before the first group initializes this engine with a stack-selection method of its choosing, or when a second method is written"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
---

# Release the stack-selection method as a selectable standards module

## What

Release the stack-selection method as a standards module that fills this engine's slot `stack-selection-method`, holds the slot's definition, and is pinned as the slot's `default_module` in `engine.yaml`, with the slot then marked required. Category: gap.

## Why It Matters

`decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` rules that a group selects its stack-selection method when it initializes this engine. Until a module fills the slot, `guideline:stack-selection` is the method everywhere and a group has nothing else to select.

## Context to Resume

- `engine.yaml` declares the slot without `required`, since the kernel's `engine-module defaults` stops when a required slot is left unfilled and no module fills this one yet (the kernel's `artifact-types/registry.md` § Engine Identity and § Module Selection and Lock).
- A slot's definition lives in a slot registry (`registries/slots.md`) in a module in force or in the selecting repository; the module that fills the slot usually holds it, so selecting the module brings the definition.
- An engine cites only the kernel and the standards it selects, so once the method is a module, this engine's guideline either moves into it or becomes the engine's override of it; `registry:stack-layers` moves with the method.
- The method's steps and records are patterns since `decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns` (`pattern:stack-selection-inputs`, `pattern:layered-stack-evaluation`, `pattern:stack-review-at-selection`, `pattern:stack-recommendation`, `pattern:onboarding-a-product-stack`, `pattern:stack-review`); they move with the method too.

## Intended Shape

A module in the standards repository, released at a tag, that fills `stack-selection-method`; `engine.yaml` names it as the slot's default and marks the slot required; `guideline:stack-selection` states which method is in force by reading the selection.
