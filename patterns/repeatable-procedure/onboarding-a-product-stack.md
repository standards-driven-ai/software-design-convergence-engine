---
pattern_uuid: 4cabb3f6-1b64-43b1-b187-c9cd11d2a07d
pattern_slug: onboarding-a-product-stack
title: "Onboarding a Product's Stack"
record_schema_version: 2
scope: repository
standing: active
pattern_type: repeatable-procedure
governed_by:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
related_records:
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# Onboarding a Product's Stack

## Applies To

The first time a product comes to this engine: before any of its use cases is designed, its stack is settled and recorded in the first version of its system's technical design. The onboarding session carries it out, in one of two forms by whether the product already runs on a stack. Why: `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`.

## Shape

### A New Product

1. Complete the inputs (`pattern:stack-selection-inputs`).
2. Recommend a stack (`pattern:layered-stack-evaluation`).
3. Run the review at selection (`pattern:stack-review-at-selection`).
4. Put the recommendation to the member (`pattern:stack-recommendation`).
5. Write the first version of the system's technical design, holding the stack (`pattern:technical-design-parts` § Shape, part 25), before any use case is designed.

### A Product That Already Has a Stack

1. Complete the inputs (`pattern:stack-selection-inputs`).
2. Judge the fit of the stack in hand as if the product were new (`pattern:layered-stack-evaluation`, judging fit).
3. Record each difference from what the evaluation recommends either as a departure, with its reason and predicted consequence (`pattern:technical-design-parts` § Shape, part 23), or as debt, with a defined target and a trigger.
4. Write the first version of the system's technical design, holding the stack (part 25), before any use case is designed.

## Example

```text
Product with a stack in hand: inputs complete (two asked, recorded in parts 16 and 17).
Fit judged: compute fits; operational-data is a departure (relational store where the standard selects key-value);
  recorded in part 23: reason "existing data and team knowledge", predicted consequence "higher idle cost".
Search is a misfit (fails the 400 ms target): recorded as debt, target "hosted search", trigger "p95 search over 400 ms for a week".
First version of the system's technical design written with part 25 filled.
```
