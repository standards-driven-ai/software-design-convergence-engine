---
pattern_uuid: 18ea774a-9b43-44bc-978f-0e3b10e855b6
pattern_slug: stack-recommendation
title: "A Stack Recommendation"
record_schema_version: 2
scope: repository
standing: active
pattern_type: data-shape
governed_by:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
related_records:
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# A Stack Recommendation

## Applies To

What the selecting session puts to the member once a stack has passed `pattern:stack-review-at-selection`: the result of `pattern:layered-stack-evaluation`, one line per layer, and the one question the member answers. The member reads it and answers; when the answer is to walk through it, the session walks the member through the lines. When the question may be left out, and how far a member's preference reaches: `guideline:stack-selection` § Putting It to the Member. Why: `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`.

## Shape

One line per layer of `registry:stack-layers`, in the registry's order:

| Part | Holds | Present |
| --- | --- | --- |
| Layer | The layer's value in `registry:stack-layers` | Always |
| Choice | The option chosen, or "none" | Always |
| Rule | The rule of the layer standard that produced the choice, by citation; where no layer standard decided, "chosen by the session" and the design choice it is recorded under (`pattern:technical-design-parts` § Shape, part 22) | Always |

Then the one question, worded as: **"Apply this stack, or walk through it?"**

Nothing in it tries to detect the member's experience.

## Example

```text
provider            cloud provider A          standing choice (workspace provider decision)
client-platform     none                      no interface in the use cases
language            TypeScript                language standard: one language across the product
framework           none                      no rendered pages; functions only
compute             function-as-a-service     compute standard: experiment posture prefers scale-to-zero compute
operational-data    key-value store           operational-data standard: access patterns known and keyed
search              hosted search             forced by pairing: the store cannot answer free-text search
file-storage        none                      no files in the use cases
email               none                      no email in the use cases
payments            none                      no payments in the use cases
observability       provider's own            observability standard: the provider's service at this load
build-and-release   provider's pipeline       build-and-release standard: the provider's pipeline for a single repository
secrets             provider's secret store   secrets standard: the provider's store

Apply this stack, or walk through it?
```

## Conformance Question

> Does the recommendation give, for every layer in the registry's order, exactly one choice (or "none") and the rule that produced it, and end with the single question to apply it or walk through it?
