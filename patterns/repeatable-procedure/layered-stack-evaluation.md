---
pattern_uuid: 366b7e14-be76-4550-846b-78d7877a4d06
pattern_slug: layered-stack-evaluation
title: "Evaluating a Stack Layer by Layer"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# Evaluating a Stack Layer by Layer

## Applies To

The one function behind every stack selection: recommending a stack for a product, and judging the fit of a stack in hand, for a new product, a product that already has a stack, or a stack review. The selecting session carries it out once the inputs are complete (`pattern:stack-selection-inputs`); `pattern:stack-review-at-selection` then reads its result. The judgements it relies on (whose weighing applies, when a paid option is allowed, how figures are cited) are in `guideline:stack-selection`. Why: `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`.

## Shape

1. **Take the layers of `registry:stack-layers` in the registry's order,** the group's standing choices first, since provider and client platform constrain what follows. "None" is an answer for any layer. A need no layer covers is raised on the feedback path (`pattern:undecided-choice-report`), never fitted into another layer.
2. **For each layer, filter.** Exclude every option that fails a requirement, a target or the run-cost ceiling.
3. **For each layer, order what is left** by the layer standard's order of preference for the product's posture, applying its closed questions, conditions and default. A standing choice of the group keeps its place unless the layer standard says another option costs materially less, by the margin that standard states.
   - **Recommending:** the first option in that order is the layer's choice, recorded with the rule that produced it.
   - **Judging fit:** the layer in hand is marked *fits* when it is that choice; *misfit* when it fails a requirement, a target, the posture or the run-cost ceiling; *departure* when it differs from that choice and breaks nothing.
4. **When no option passes the filters,** stop the layer and put the outcome to the member with the cheapest relaxation of an input that would let an option pass.
5. **When no layer standard decides,** the session chooses, records the choice under the design's design choices (`pattern:technical-design-parts` § Shape, part 22) with the alternatives weighed, and reports the gap (`pattern:undecided-choice-report`).
6. **Test the whole stack across layers:**
   1. *Budget:* the sum of every layer's cost at each stated load, and the sum of fixed minimums when idle, each within the run-cost ceiling.
   2. *Posture:* every choice is allowed by the product's posture.
   3. *Pairing:* each choice is costed with what it forces in another layer; a store that cannot answer a required query forces a search layer, and that layer's cost counts against the store.

   A choice that fails a test is a misfit: it fails the run-cost ceiling, the posture or a target.

The result is one line per layer (`pattern:stack-recommendation`), with each misfit and departure marked when judging fit.

## Example

```text
Layer: compute (posture: experiment; ceiling: 5 a month idle, 40 at 50 req/min)
  Filter: always-on container excluded (idle minimum 18 > ceiling 5).
  Order (layer standard, experiment posture): function-as-a-service, then managed container.
  Choice: function-as-a-service, rule "experiment posture prefers scale-to-zero compute".
Layer: primary store
  Filter: none excluded.
  Order: key-value store first.
  Choice: key-value store, rule "access patterns known and keyed".
Across layers:
  Pairing: the key-value store cannot answer the required free-text search; it forces a search layer, costed 30 at load.
  Budget at 50 req/min: 6 + 4 + 30 = 40, within 40. Idle: 0 + 1 + 0 = 1, within 5.
  Posture: every choice allowed.
```
