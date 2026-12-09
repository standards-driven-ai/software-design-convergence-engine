---
backlog_item_uuid: 4d2c68b9-d70a-4970-8280-c7fee3bbe845
backlog_item_slug: layer-defaults-for-the-first-products
title: "State a default for each layer the first products need, starting with a content site and an app"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-08
discovered_by: "A Software Design session, 2026-12-08"
trigger: "A selection finds every layer falls to the session, the first product is onboarded by judging the fit of its stack, or the first technical design for a content site or an app reaches its stack"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary"}
  - {record_kind: guideline, record_uuid: 53089c73-9b7c-4041-a48e-213ffd09073f, record_title: "Design Principles"}
---

# State a default for each layer the first products need, starting with a content site and an app

## What

A stated default for each layer of `registry:stack-layers` that the first products need, starting with a content site and an app, each in a layer standard backed by a Decision. Other layers stay without a default until a product needs one. Category: gap.

## Why It Matters

Until a layer has a stated default, `guideline:stack-selection` leaves the choice to the session, which records it as a design choice; two sessions may choose differently, and an existing content site must be moved onto an engine by judging the fit of its stack.

## Context to Resume

- The two stack bundles first wanted are a content site and an app; a bundle is a filled set of layers (`decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`). Which product comes first is not fixed; a content site together with an in-depth app is a candidate pairing.
- Candidate choices already in use: a static export for content sites, a single-page app for interactive apps without search needs, a server-rendering framework for apps with server logic; static hosting first, with vendor services behind small interfaces.
- Delivery rules are standards: each project selects its delivery process as a standard coherent with its stack and goals (`decision:2026-11-27-data-contracts-and-validation` § Consequences); each layer default for `build-and-release` offers the delivery standards to select from.
- Vendor and product names belong in the stack choice, never in domain names (`guideline:design-principles` § Vendor independence).
- The cost rule applies to every default: a paid option is never the default over a free one unless the value it offers is stated (`guideline:stack-selection` § Cost).
- Open: how a stack's versions follow the 14-day minimum release age.
- The operational-data layer has its own item (`backlog:operational-data-layer-standard`).
- **Priority raised on 2026-12-09, when the trigger was met.** A test of the method on four invented briefs (`backlog:stack-selection-test-on-invented-briefs`) found that, with no layer standard, every layer of every selection is the session's choice, so the method cannot yet produce a selection two sessions make for the same reason. This item is the lasting fix; until it lands, `backlog:interim-order-where-no-layer-standard-decides` proposes an interim order. The test also found layers the first products need that `registry:stack-layers` lacks (`backlog:needs-no-stack-layer-covers`), and terms each default's cost rests on (`backlog:stack-cost-rules-need-defined-terms`).

## Intended Shape

One layer standard per layer the first products need, each with closed questions, conditions, a default and an order of preference per posture.
