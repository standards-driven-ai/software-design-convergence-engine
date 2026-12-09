---
pattern_uuid: dcc20d23-8b94-485f-9177-fd89f8affc38
pattern_slug: case-set-orchestration-function
title: "Case Set: Orchestration Function"
record_schema_version: 1
scope: repository
standing: active
pattern_type: test-case-set
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Case Set: Orchestration Function

## Applies To

The test cases every `composed` unit (`registry:function-layers`) whose responsibility is coordinating other units must be given: it holds no policy and does no I/O except through its delegates. A unit that both orchestrates and computes holds two responsibilities and is escalated. Tests stub the direct delegates only. Cited by the design's test specifications (`guideline:test-specifications`) and applied through `pattern:deriving-required-test-cases`. Each case carries a UUID and a permanent identifier (`orchestration-function#{words}`); neither is ever reused, and a removed case leaves its identifier retired. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Base Cases

| Identifier | UUID | Case |
| --- | --- | --- |
| `orchestration-function#stops-and-propagates-on-delegate-failure` | `0a37555c-be8f-4774-b3c8-6a28cf455a91` | When an early delegate fails, later delegates are not called, and the failure propagates unchanged: its type is kept, and it is neither wrapped nor swallowed unless that is documented. Where the contract has later delegates run despite an earlier failure (validators that each report their failures, for one), the contract's arrangement is asserted instead |
| `orchestration-function#places-delegate-results-per-contract` | `d1b2aeb8-e99c-4575-8fa7-e1b06bf228ef` | Each delegate's result appears where the contract places it, shown with sentinel results that can be told apart |
| `orchestration-function#behaviour-parameters-change-orchestration` | `5c1339a3-79c1-4280-8160-09a02230dc47` | For each parameter that selects behaviour (a flag, a mode, an optional callable), every documented class of combination is covered and shown to change what is orchestrated |
| `orchestration-function#derives-delegate-arguments-from-inputs` | `a8277694-00eb-435f-a0a5-3f64ea105688` | Each delegate is called with arguments derived from the inputs: each input is varied on its own, and the delegate argument it feeds is asserted to change |
| `orchestration-function#asserts-only-contractual-order` | `283fedbb-9b7a-4ba4-896a-d8754d2e6de9` | Order is asserted only where it is part of the contract (validation before a write), never where it is incidental |

### Variants

None. A subtype such as an aggregator over a fan-out would be added here as a variant.

### Extensions

None yet. A unit that owns a retry wrapper takes an extension not yet written, and is escalated (`pattern:deriving-required-test-cases`).

### Acceptable Survivors

Configuration parameters passed to cross-cutting managers. A survivor in how arguments are routed is not acceptable: it shows a `orchestration-function#derives-delegate-arguments-from-inputs` test is missing.

## Example

Illustrative only: the YAML shows which cases the rules select for one unit, and is not a format this pattern prescribes for recording that selection.

A bakery's unit that plans a batch by validating the request, reserving oven time and writing the batch:

```yaml
unit: plan-batch
case_set: case-set-orchestration-function
required_cases:
  - orchestration-function#derives-delegate-arguments-from-inputs
  - orchestration-function#places-delegate-results-per-contract
  - orchestration-function#asserts-only-contractual-order
  - orchestration-function#stops-and-propagates-on-delegate-failure
  - orchestration-function#behaviour-parameters-change-orchestration
extensions: []
```

## Conformance Question

> Does the unit's test specification hold every base case, stub only direct delegates, and escalate a retry wrapper the unit owns?
