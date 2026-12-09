---
backlog_item_uuid: 8e0816c2-ef15-4331-aaa2-8888b3c089ad
backlog_item_slug: interim-order-where-no-layer-standard-decides
title: "Order a layer's options by a stated interim order where no layer standard decides"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "The next stack selection runs while a layer it fills has no layer standard"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
  - {record_kind: backlog_item, record_uuid: 4d2c68b9-d70a-4970-8280-c7fee3bbe845, record_title: "State a default for each layer the first products need, starting with a content site and an app"}
---

# Order a layer's options by a stated interim order where no layer standard decides

## What

A stated order for the options of a layer that survive the filters, used only where no layer standard decides that layer, so that two sessions given the same inputs make the same choice and can say which input decided it. Category: gap.

## Why It Matters

- **The known gap meanwhile:** no layer of `registry:stack-layers` has a layer standard (`backlog:layer-defaults-for-the-first-products`, `backlog:operational-data-layer-standard`), so every layer of every selection is "chosen by the session". The method's central rule, that the weighing is the layer standard's and not the session's, has nothing to apply; two sessions may return different stacks and both conform, since a recommendation whose every Rule reads "chosen by the session" still passes the recommendation's conformance question.
- **The evidence:** the method was applied to four invented briefs of different kinds (a small cost-sensitive public web app, an offline-first field mobile app, a regulated business-to-business API with data residency, an internal analytics tool). For every brief and every layer the session chose. Two independent runs on the regulated API agreed on every layer, yet each wrote down choices it could tie to no rule: both called the choice between two languages the team knew "a close call", with the other "equally defensible"; both ranked a managed container orchestrator and a serverless container service within one place of each other, one on the team's skills, the other on the operations load; both put two managed relational stores of one engine as close seconds. Each run said a second run could reasonably pick another provider, compute or store and still conform.
- **The order both runs used was the same, and unwritten:** the group's standing choices; lifetime and tolerance for a vendor ending a product; free before paid; the builders' knowledge; a lower fixed minimum; less to operate; a portable exit path. Their agreement is not evidence that this order is right: both runs came from the same model with no standard, and converging on the popular answer is what `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` § Challenge Statement found sessions do without one.

## Context to Resume

- **Where the rule lives:** on `main`, `guideline:stack-selection` § The Layered Evaluation, rules 3 to 5. Pull request #2 (branch `records/guidelines-to-patterns`), not merged when this item was written, moves the steps into {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"}, steps 3 to 5, and keeps the principle in `guideline:stack-selection` § The Layered Evaluation.
- **Why an interim order and not the layer standards:** it orders survivors by the inputs alone and holds no knowledge of a layer (no default, no conditions, no margins). It is a floor until a layer's standard is released, and stops applying to each layer as its standard arrives.
- **Proposed interim order,** applied after the filters; the first key that separates two options decides:
  1. The group's standing choice for the layer, cited by its workspace Decision.
  2. Lifetime: an option whose owner has announced its end of sale or end of life goes last; under `long-term`, or with a low tolerance for a vendor ending a product, so does one its owner labels beta or preview. Each status is cited to the owner's page with the date read. Whether these become filters rather than an order is `backlog:stack-selection-inputs-with-no-stated-use`.
  3. Free before paid, as `guideline:stack-selection` § Cost, rule 1 already requires, with "free" as `backlog:stack-cost-rules-need-defined-terms` proposes to define it.
  4. What the roles that build and run the product already know.
  5. The lower sum of fixed minimums when idle.
  6. Fewer parts the group must operate itself (patching, backups, upgrades), where no role runs operations.
  7. Under `long-term`: the option whose data and interfaces leave by an open format or protocol.
  8. Otherwise the session chooses, records the alternatives under the design's part 22, and states that the interim order did not separate them.
- **Open:** whether the order differs by posture beyond key 7; whether key 4 comes before key 3 when the time to first version is short; how the Rule names the deciding key (proposed: "interim order, key 4: builders' knowledge").
- **Priority:** `backlog:layer-defaults-for-the-first-products` is the lasting fix and its trigger is met (it records this test); this item is the stopgap until each layer has its standard.

## Intended Shape

- **Defined target:** a numbered interim order in `guideline:stack-selection` § The Layered Evaluation, backed by a Decision whose options include at least this order, no order (the session chooses, as now), and holding a selection until its layers have standards. {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} step 5 (rule 5 of the guideline's § The Layered Evaluation on `main`) points to it, and {record_kind: pattern, record_uuid: 18ea774a-9b43-44bc-978f-0e3b10e855b6, record_title: "A Stack Recommendation"} § Shape lets the Rule cite the key that decided.
- **Done when** two blind runs on one brief agree, or differ only where their Rules say the order did not separate the options.
- **Trigger that reopens it:** the next stack selection that fills a layer with no layer standard.
