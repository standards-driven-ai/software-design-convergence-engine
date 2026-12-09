---
pattern_uuid: e258afeb-5063-4ba2-8976-fc8a7e434bd3
pattern_slug: case-set-event-publisher
title: "Case Set: Event Publisher"
record_schema_version: 1
scope: repository
standing: active
pattern_type: test-case-set
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Case Set: Event Publisher

## Applies To

The test cases every unit that publishes one event type to the bus, as its contract states, must be given. It does not cover consuming events, calls that expect a response, or the write that triggers the event, though the order of the publish relative to that write is tested here. Cited by the design's test specifications (`guideline:test-specifications`) and applied through `pattern:deriving-required-test-cases`. Each case carries a UUID and a permanent identifier (`event-publisher#{words}`); neither is ever reused, and a removed case leaves its identifier retired. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Base Cases

| Identifier | UUID | Case |
| --- | --- | --- |
| `event-publisher#relies-on-at-least-once-delivery` | `385aec19-5002-4b94-8c55-778d02d1871f` | The publisher relies on at-least-once delivery and makes no exactly-once attempt: two calls with the same inputs yield two events that are identical (the payload is deterministic), and the payload carries the `event_uuid` consumers remove duplicates by |
| `event-publisher#publishes-exactly-one-event` | `17c035be-54c4-40a3-b20a-4aca2670d047` | Each call publishes exactly one event of the documented `event_name` and has no other side effect |
| `event-publisher#takes-every-value-from-inputs` | `d86d5391-78e2-4f18-a318-e50a64e8c1b0` | Every value comes from the publisher's inputs, `event_uuid` and `occurred_at` included; it makes no read or call to enrich the payload |
| `event-publisher#raises-on-failed-publish` | `d47e1175-229e-4245-9740-7193ef9ec7ac` | A failed publish, including a failure of one entry inside a response that otherwise succeeded, raises the documented typed error; it is never swallowed and never reported as success. What the element does next is asserted at the element |
| `event-publisher#event-matches-contract-exactly` | `9af379bb-b583-4934-9f26-e0186f17ec29` | Publishing with the documented inputs yields an event whose `event_source`, `event_name` and `event_payload` match the contract exactly: every documented field present and correctly mapped, `event_uuid`, `schema_version` and `occurred_at` present in the payload, as defined by the events-and-messaging module's {record_kind: pattern, record_uuid: 0295ac4e-9e9d-48f8-805e-ed0a0cb2b3b7, record_title: "The Event Payload Floor"}, nothing added and nothing dropped |
| `event-publisher#publishes-only-after-successful-write` | `c8047dee-4876-422f-8e08-1f0b41710ecf` | For an event that follows a change of state, asserted at the use-case unit that emits it: a successful triggering write is followed by the event and a failed one is not, and any further documented ordering is asserted |

### Variants

None.

### Extensions

None yet. An element that documents a retry of its own for publishing takes an extension not yet written, and is escalated (`pattern:deriving-required-test-cases`).

### Acceptable Survivors

Message formatting and client configuration. A survivor in the `event_source` or `event_name` constants, a field mapping, or the order of write then emit is never acceptable.

## Example

Illustrative only: the YAML shows which cases the rules select for one unit, and is not a format this pattern prescribes for recording that selection.

A library's unit that announces a book has been returned:

```yaml
unit: publish-book-returned
case_set: case-set-event-publisher
required_cases:
  - event-publisher#event-matches-contract-exactly
  - event-publisher#takes-every-value-from-inputs
  - event-publisher#publishes-only-after-successful-write
  - event-publisher#relies-on-at-least-once-delivery
  - event-publisher#raises-on-failed-publish
  - event-publisher#publishes-exactly-one-event
extensions: []
```

## Conformance Question

> Does the unit's test specification hold every base case, and escalate a retry for publishing that the element documents of its own?
