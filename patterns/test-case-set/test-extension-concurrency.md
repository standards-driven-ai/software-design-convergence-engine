---
pattern_uuid: d2c1b851-0c03-4db6-8856-9cb9137dff33
pattern_slug: test-extension-concurrency
title: "Test Extension: Concurrency"
record_schema_version: 1
scope: repository
standing: active
pattern_type: test-case-set
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Test Extension: Concurrency

## Applies To

The cases a unit adds to its case set when it has this property, attached by step 3 of `pattern:deriving-required-test-cases`. The guards it tests are chosen by `guideline:concurrency-control-by-write-origin`. Each case carries a UUID and a permanent identifier (`extension-concurrency#{words}`); neither is ever reused, and a removed case leaves its identifier retired. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Trigger

The unit protects shared state with conditional writes, or its documentation says it may safely run as several simultaneous invocations.

### Cases

| Identifier | UUID | Case |
| --- | --- | --- |
| `extension-concurrency#rejects-replaced-state` | `1fe640e4-0743-4cd2-92f6-3bfa5ddf2d34` | An attempt that cites state since replaced fails against the replacement and leaves it untouched |
| `extension-concurrency#storage-condition-decides-race` | `ceff594d-7b9d-4018-95bc-0aa68c3d1f3f` | Two interleaved attempts on the same state: exactly one succeeds, decided by the storage condition and not by a check in the handler, shown by changing the state after the unit reads it and before its conditional write lands |
| `extension-concurrency#loser-receives-documented-outcome` | `3f84f58d-fef3-4218-ac48-3d3a9b8f486e` | Of two interleaved attempts on the same state, the one that loses receives the documented outcome, and the state the winner wrote is unchanged: for a user-initiated update guarded by `If-Match`, `412` with `PRECONDITION_ERROR`; for a system write, the failure its own guard documents (`guideline:concurrency-control-by-write-origin`) |

### How Interleavings Are Produced

Deterministically: a stub whose first read returns the state before the race and whose write enforces the condition after it, or a local store. Threads, sleeps and tests that depend on timing are never used; a race test that is flaky is worse than none.

## Example

Illustrative only: the YAML shows which cases the rules select for one unit, and is not a format this pattern prescribes for recording that selection.

A library's unit that renews a loan of a book on condition that its renewal count is unchanged since it was read adds:

```yaml
unit: write-renewal
extensions:
  - extension: test-extension-concurrency
    required_cases:
      - extension-concurrency#storage-condition-decides-race
      - extension-concurrency#loser-receives-documented-outcome
      - extension-concurrency#rejects-replaced-state
```

## Conformance Question

> Does each unit that guards shared state with a conditional write, or is documented as safe under simultaneous invocation, hold every case of this extension, with every interleaving produced deterministically?
