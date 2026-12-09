---
pattern_uuid: c0d4092e-f389-40af-96c1-9b3495f2d545
pattern_slug: case-set-event-consumer
title: "Case Set: Event Consumer"
record_schema_version: 1
scope: repository
standing: active
pattern_type: test-case-set
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Case Set: Event Consumer

## Applies To

The test cases every handler that consumes events from the bus must be given. Delivery is assumed to be at least once and out of order (`guideline:data-contracts-and-validation` § Events and messages), so idempotency is part of the base cases. Cited by the design's test specifications (`guideline:test-specifications`) and applied through `pattern:deriving-required-test-cases`. Each case carries a UUID and a permanent identifier (`event-consumer#{words}`); neither is ever reused, and a removed case leaves its identifier retired. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Base Cases

| Identifier | UUID | Case |
| --- | --- | --- |
| `event-consumer#does-only-documented-work` | `16cc7f36-aa4c-4d55-b7b8-5ae87441824f` | On both the success and the failure paths, the handler does only its documented work |
| `event-consumer#rejects-malformed-fields-and-unknown-schema-version` | `c12027b7-081e-4b45-9404-4b587e0b984b` | Each consumed field, when missing or malformed, and a `schema_version` the handler does not know, follow the documented failure path with no partial side effect |
| `event-consumer#lapsed-claim-is-reclaimed` | `7585cde9-6c00-4983-bc1f-6ff41e80907f` | Where the consumer claims the event before effects that cannot share the marker's transaction: a delivery that meets a claim whose expiry has passed claims it again and does the work, and each effect made under the claim is idempotent on its own key derived from `event_uuid`, so an effect the lapsed holder already made lands once |
| `event-consumer#failed-effect-leaves-no-marker` | `1a3a4441-22fa-4bcc-adf6-a305c02a3b0c` | An effect that fails leaves no marker, since the marker is written in the same transaction as the effects, never ahead of them; the retry does the work again in full |
| `event-consumer#carries-out-documented-steps` | `1a299dca-4e12-48e3-a419-a3cc40417e5d` | A payload that conforms makes the handler carry out each documented step with the documented values: its writes, its invocations and the events it emits |
| `event-consumer#propagates-persistent-downstream-failure` | `d2baabe0-93d9-49e6-8645-72ac29a62ae5` | A downstream failure that persists propagates, so retry and dead-letter handling engage; it is not swallowed, and no partial work is committed |
| `event-consumer#live-claim-makes-delivery-retry` | `161e6682-7248-4954-833f-cc4c55f8ea19` | Where the consumer claims: a delivery that meets a claim not yet expired fails so that delivery retries, and is never acknowledged as handled |
| `event-consumer#claim-released-on-failure` | `1898ee9d-2d8d-4cc0-8d91-695e7598f82f` | Where the consumer claims: a failure under the claim releases it, so the next delivery may claim at once, and the event is not marked handled |
| `event-consumer#applies-duplicate-delivery-once` | `0461c615-7cf2-4d37-bc60-8176115c197f` | The same event delivered twice produces its side effects exactly once, through the documented mechanism (a durable marker keyed by the payload's `event_uuid`, the events-and-messaging module's {record_kind: pattern, record_uuid: d7c4a3bd-903b-4036-804b-832fdc11f857, record_title: "Consumed-Event Marker"}); a late replay after the work is complete sends no notification again and emits no event again |

### Variants

Select `reconciliation` when the handler mirrors external or cross-service state locally, a projection included (`guideline:services-own-their-data`); `notification-trigger` when it composes and sends a notification; neither, and the base cases stand alone.

| Variant | Identifier | UUID | Case |
| --- | --- | --- | --- |
| `reconciliation` | `event-consumer#announces-applied-change-after-write` | `23bb7f1b-7453-489d-9216-cb83c1137e8b` | Where the handler announces the change it applied, that event has the documented `event_source`, `event_name` and `event_payload` and goes out only once the write has succeeded |
| `reconciliation` | `event-consumer#keeps-newer-local-data` | `cc6e8dc4-e714-4c8b-9f9d-ec9af85bb9d6` | An event that predates the local copy's last change leaves the newer data in place |
| `reconciliation` | `event-consumer#creates-then-updates-documented-record` | `a456e992-4002-430c-ae88-6c25b4f2bd3a` | Creation on first sight and update afterwards both yield the documented record |
| `notification-trigger` | `event-consumer#notify-failure-leaves-triggering-state` | `634af827-7a89-4b0f-b98b-020453629d5e` | A failure to notify leaves the triggering state as it was, not rolled back |
| `notification-trigger` | `event-consumer#notification-carries-documented-fields` | `e54b8277-2a28-4714-b28b-83420d80cf19` | The notification carries exactly the documented fields, mapped from the payload |

### Extensions

`pattern:test-extension-idempotency` attaches to every consumer, since its delivery is at least once, and adds its cases to `event-consumer#applies-duplicate-delivery-once`. A handler that documents a retry policy of its own takes an extension not yet written, and is escalated (`pattern:deriving-required-test-cases`).

### Acceptable Survivors

Message formatting and the parameters that configure dependencies. A survivor in a duplicate-removal key, a condition or a field mapping is never acceptable.

## Example

Illustrative only: the YAML shows which cases the rules select for one unit, and is not a format this pattern prescribes for recording that selection.

A parcel courier's handler that keeps a local copy of a depot's route assignments current from the depot system's events, and announces each change it applies:

```yaml
unit: mirror-route-assignment
case_set: case-set-event-consumer
variant: reconciliation
required_cases:
  - event-consumer#carries-out-documented-steps
  - event-consumer#applies-duplicate-delivery-once
  - event-consumer#failed-effect-leaves-no-marker
  - event-consumer#rejects-malformed-fields-and-unknown-schema-version
  - event-consumer#propagates-persistent-downstream-failure
  - event-consumer#does-only-documented-work
  - event-consumer#keeps-newer-local-data
  - event-consumer#creates-then-updates-documented-record
  - event-consumer#announces-applied-change-after-write
extensions: [test-extension-idempotency]
```

## Conformance Question

> Does the handler's test specification hold every base case (the claim cases wherever the consumer claims), the cases of the one variant its rules select and the idempotency extension's, and escalate a retry policy the handler documents of its own?
