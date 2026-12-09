---
pattern_uuid: 2ce6a34b-43ba-421c-9557-0e245c3e453a
pattern_slug: test-extension-idempotency
title: "Test Extension: Idempotency"
record_schema_version: 1
scope: repository
standing: active
pattern_type: test-case-set
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Test Extension: Idempotency

## Applies To

The cases a unit adds to its case set when it has this property, attached by step 3 of `pattern:deriving-required-test-cases`. An event consumer already holds idempotency in its base cases (`pattern:case-set-event-consumer`); this extension adds to them. Each case carries a UUID and a permanent identifier (`extension-idempotency#{words}`); neither is ever reused, and a removed case leaves its identifier retired. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Trigger

The unit receives at-least-once delivery, or its clients are documented as retrying.

### Cases

| Identifier | UUID | Case |
| --- | --- | --- |
| `extension-idempotency#failed-effect-leaves-no-marker` | `66053281-bd9e-4e7b-bc91-c10ad9ef6790` | Where the duplicate-removal marker is written in the same transaction as the effects: an effect that fails leaves no marker, so the retry does the work again in full |
| `extension-idempotency#live-claim-makes-delivery-retry` | `1fb27768-2c48-463c-a661-2f2696018135` | Where the unit claims the request or event before effects that cannot share the marker's transaction: a repeat that meets a claim not yet expired fails so that delivery retries, and is never acknowledged as done |
| `extension-idempotency#handles-duplicate-key-as-documented` | `4379119c-7dc4-499c-a5e4-21f00fda4c14` | Where a key for removing duplicates is documented (an event's `event_uuid`, or an idempotency key on a retried request): a repeat with the same key is absorbed, a different key is processed on its own, and a repeated key carrying a different payload is handled as documented (rejected, or the first one wins), never a quiet divergence |
| `extension-idempotency#ignores-late-duplicate` | `22268972-88d3-4c6d-9aba-34eabecb335c` | A duplicate that arrives after the work and its downstream effects are complete does not set them off again |
| `extension-idempotency#claim-released-on-failure` | `b8489917-d34e-4851-9682-6fc45c574ee9` | Where the unit claims: a failure under the claim releases it, so the next delivery may claim at once, and nothing is marked handled |
| `extension-idempotency#lapsed-claim-is-reclaimed` | `ae08c9a4-e366-46c6-89e6-0c9e2b18c46a` | Where the unit claims: a repeat that meets a claim whose expiry has passed claims it again and does the work, and each effect made under the claim is idempotent on its own key, derived from the request or event identifier, so an effect the lapsed holder already made lands once |
| `extension-idempotency#processes-duplicate-once` | `a85ee82d-696a-476b-8775-dfd0e58b1927` | The same request or event processed twice produces exactly one write, one event and one notification |

## Example

Illustrative only: the YAML shows which cases the rules select for one unit, and is not a format this pattern prescribes for recording that selection.

A bakery's unit that accepts a batch request from a client that retries on timeout, with a documented request key, adds:

```yaml
unit: accept-batch-request
extensions:
  - extension: test-extension-idempotency
    required_cases:
      - extension-idempotency#processes-duplicate-once
      - extension-idempotency#failed-effect-leaves-no-marker
      - extension-idempotency#handles-duplicate-key-as-documented
      - extension-idempotency#ignores-late-duplicate
```

## Conformance Question

> Does each unit with at-least-once delivery or documented client retries hold `extension-idempotency#processes-duplicate-once` and `extension-idempotency#ignores-late-duplicate`, `extension-idempotency#handles-duplicate-key-as-documented` wherever a key for removing duplicates is documented, `extension-idempotency#failed-effect-leaves-no-marker` wherever the marker shares the effects' transaction, and the three claim cases wherever the unit claims?
