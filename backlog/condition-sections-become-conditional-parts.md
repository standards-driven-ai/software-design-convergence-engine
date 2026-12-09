---
backlog_item_uuid: 39f0b00f-22de-4fca-916a-15c02698a237
backlog_item_slug: condition-sections-become-conditional-parts
title: "Turn the sections held for one facet into conditional parts keyed to it"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [debt]
discovered_on: 2026-12-09
discovered_by: "A Software Design session, 2026-12-09"
trigger: "This engine's kernel pin supports conditional parts held by an engine"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 917b6201-88fd-4935-93bd-f2c84601b146, record_title: "A paged list uses cursor pagination or limit and offset, each under its own condition"}
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Turn the sections held for one facet into conditional parts keyed to it

## What

Six sections of this engine's standards hold only where one facet is in force. Each is written as its own "When …" section, so it can be lifted out whole:

- `guideline:data-contracts-and-validation` § When a List Is Paged by Cursor, for the facet `paging-style-cursor`.
- `guideline:data-contracts-and-validation` § When a List Is Paged by Limit and Offset, for the facet `paging-style-limit-offset`.
- `pattern:case-set-api-endpoint-handler` § When a Gateway Authorizer Authenticates the Route, for the facet `api-front-door-aws-api-gateway`.
- `guideline:browser-origin-allowlist` § When the API Front Door Is Amazon API Gateway, for the facet `api-front-door-aws-api-gateway`.
- `pattern:case-set-persistence-adapter` § When the Datastore Is DynamoDB, for the facet `datastore-dynamodb`.
- `guideline:data-contracts-and-validation` § When the Payload Format Is JSON, for the facet `payload-format-json`.

Category: debt.

## Why It Matters

While these are sections of the core record, a design that has no such facet still reads them, and nothing checks that a design that has the facet applies them. As conditional parts keyed to their facets, they apply exactly where the facet is in force.

## Context to Resume

- **Defined target:** each section moves to `conditional-parts/{facet}/{record path}`, keyed to the same facet the technology-facets standard module defines. The core record keeps no text that assumes the facet, and the cases and statements keep their identifiers.
- **Known gap meanwhile:** the sections stay in the core records, each opening with the facet it holds for.
- **Blocker:** at the kernel commit this engine pins (`9ee3324761b3ba2c1aac9cb47848f4238f87ff20`), a conditional part is named only as something a standard module may key to another (`artifact-types/registry.md`, the `requires` field; `guideline:standard-modules`); no record kind gives an engine's own records conditional parts (searched: "conditional part" across the kernel at that commit). Moving the pin comes first, and so does selecting the technology-facets module (`backlog:select-the-standard-modules-these-standards-cite`).

## Intended Shape

Six conditional parts in this engine, the core records free of them, and lint checking each part's facet.
