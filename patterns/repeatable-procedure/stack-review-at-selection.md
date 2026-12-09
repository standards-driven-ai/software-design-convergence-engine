---
pattern_uuid: b3d96ee8-d98a-4992-9b77-698528135050
pattern_slug: stack-review-at-selection
title: "The Review at Selection"
record_schema_version: 2
scope: repository
standing: active
pattern_type: repeatable-procedure
governed_by:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
related_records:
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# The Review at Selection

## Applies To

The independent check of a proposed stack before it is put to the member, run once `pattern:layered-stack-evaluation` has produced a recommendation for a new product, a product being onboarded or a stack review. An agent that did not make the selection carries it out; the selecting session reads its answers. Why the reviewer is kept from the layer standard: `guideline:stack-selection` § The Review at Selection. Why: `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`.

## Shape

1. **The reviewer is an agent that did not make the selection.** It is given the inputs (`pattern:stack-selection-inputs`) and the proposed stack, and not the layer standards.
2. **Take each layer `registry:stack-layers` marks hard to reverse.** Other layers take the layer standard's answer without this review.
3. **For each such layer, answer three closed questions:**
   1. Can this layer meet each target?
   2. Can it meet the run-cost ceiling when idle and at the growth load?
   3. Can it meet each written constraint?
4. **Each "no" is a misfit,** returned to the selection with the question it failed.
5. **Record the outcome** for each reviewed layer: passed, or the misfits returned. The outcome is kept with the layer's record in the design (`pattern:technical-design-parts` § Shape, part 25).

## Example

```text
Layer: operational-data (hard to reverse)
  Meets each target? yes: 400 ms p95 search via the paired search layer.
  Meets the run-cost ceiling idle and at growth load? no: growth load 500 req/min puts the store at 70 a month against a ceiling of 60.
  Meets each written constraint? yes: data stays in the stated region.
Outcome: misfit (run-cost ceiling at growth load), returned to the selection.
```
