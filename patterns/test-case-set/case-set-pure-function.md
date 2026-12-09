---
pattern_uuid: bdcc7928-f3ee-4aeb-b48c-a352195e69e7
pattern_slug: case-set-pure-function
title: "Case Set: Pure Function"
record_schema_version: 1
scope: repository
standing: active
pattern_type: test-case-set
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Case Set: Pure Function

## Applies To

The test cases every unit in the `atomic-pure` layer (`registry:function-layers`) must be given: a deterministic transformation with no I/O and no side effects. A unit that reads a clock, randomness, a store or a service is not pure and takes the case set for what it touches. Cited by the design's test specifications (`guideline:test-specifications`) and applied through `pattern:deriving-required-test-cases`. Each case carries a UUID and a permanent identifier (`pure-function#{words}`); neither is ever reused, and a removed case leaves its identifier retired. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Base Cases

| Identifier | UUID | Case |
| --- | --- | --- |
| `pure-function#raises-documented-error-type-for-malformed-input` | `8e648c18-3942-457a-8737-90693d589a78` | Each input given malformed or of the wrong type raises the documented error type; the test asserts the type, not the message |
| `pure-function#each-parameter-changes-output` | `790e9f6a-e2b0-41a3-bd4d-e89cc42a3b2f` | For each parameter, tests that change that parameter alone and see a different output |
| `pure-function#returns-exact-output` | `cd449397-8bc1-4303-abb0-a0175b71ea93` | Each documented behaviour has a test with representative inputs that asserts the exact output, by exact equality, never by shape alone |
| `pure-function#handles-absent-optional-input` | `2d567f64-a8d9-4d50-ab86-685b5afe096d` | Each optional or nullable input, when absent, shows the documented behaviour for an absent value |
| `pure-function#covers-every-documented-edge` | `6efabd5f-79e0-4d90-97fa-638a1010d50b` | A test at every documented edge: empty collections, zero, negatives, the minimum, the maximum, and one either side of each threshold |

### Variants

At most one variant applies; a unit that matches two is escalated (`pattern:deriving-required-test-cases`), and a unit that matches none takes the base cases alone.

| Variant | Selected when |
| --- | --- |
| `calculation` | The result is numeric or monetary |
| `parser-normalizer` | The unit converts a representation or puts it in canonical form |
| `predicate-validator` | The unit returns a boolean, or raises when its input is invalid |

| Variant | Identifier | UUID | Case |
| --- | --- | --- | --- |
| `calculation` | `pure-function#asserts-precision-and-rounding` | `512ef626-79e7-42df-ac6e-adae90a9bdc3` | Precision and rounding are asserted wherever the direction matters: money by exact decimal equality, floating point with an explicit tolerance |
| `calculation` | `pure-function#covers-zero-and-negative-inputs` | `acd1185f-5ae8-4d89-bb7c-b370618cd571` | Zero and negative inputs, where the domain admits them |
| `calculation` | `pure-function#uses-golden-values` | `9cd6a29d-6e9a-421c-be93-938fe8977447` | Expected values are golden values taken from the governing specification, never computed in the test by implementing the formula again |
| `parser-normalizer` | `pure-function#rejects-each-malformation-class` | `a2e619cc-fb10-4a1e-b7cc-d1d5094d8e4c` | Each documented class of malformation is rejected with the documented error type |
| `parser-normalizer` | `pure-function#normalizing-is-idempotent` | `4df6ef29-9f54-4612-bb6e-7cecd8b31f32` | Normalizing a value already normalized returns it unchanged |
| `parser-normalizer` | `pure-function#round-trips-where-inverse-exists` | `eef47254-4667-4036-b96b-f689a35dc299` | A round trip, where an inverse exists |
| `predicate-validator` | `pure-function#tests-each-comparison-at-boundary` | `42b834f8-97ba-471b-9c82-2de5c3e54128` | Each comparison is tested at its boundary and next to it |
| `predicate-validator` | `pure-function#decides-each-condition-both-ways` | `ef9ff1b8-5bff-467a-ae28-d0f28d96d950` | Each condition is seen deciding both true and false |

### Extensions

`pattern:test-extension-concurrency` attaches only when the unit is documented as called concurrently over shared mutable arguments; that contradicts purity, so the design is escalated before the extension is applied.

### Acceptable Survivors

Error-message formatting only.

## Example

Illustrative only: the YAML shows which cases the rules select for one unit, and is not a format this pattern prescribes for recording that selection.

A library's unit that computes the fee owed on a book returned late, from the days late and the daily rate:

```yaml
unit: calculate-late-return-fee
case_set: case-set-pure-function
variant: calculation
required_cases:
  - pure-function#returns-exact-output
  - pure-function#covers-every-documented-edge
  - pure-function#raises-documented-error-type-for-malformed-input
  - pure-function#handles-absent-optional-input
  - pure-function#each-parameter-changes-output
  - pure-function#uses-golden-values
  - pure-function#asserts-precision-and-rounding
  - pure-function#covers-zero-and-negative-inputs
extensions: []
```

## Conformance Question

> Does the unit's test specification hold every base case, the cases of the one variant its rules select, and no extension except concurrency after an escalation?
