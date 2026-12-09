---
pattern_uuid: 281bf284-fe9c-498a-990d-8d624647463c
pattern_slug: case-set-persistence-adapter
title: "Case Set: Persistence Adapter"
record_schema_version: 1
scope: repository
standing: active
pattern_type: test-case-set
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Case Set: Persistence Adapter

## Applies To

The test cases every unit whose responsibility is reading or writing a store must be given: building keys, mapping attributes, condition expressions and translating the store's errors, with no policy of its own. Unit tests replace the SDK client at the adapter's edge and check every request's exact shape; integration tests repeat those operations against a real store or a local stand-in. A conditional write that protects a security invariant is tested at both levels. Cited by the design's test specifications (`guideline:test-specifications`) and applied through `pattern:deriving-required-test-cases`. Each case carries a UUID and a permanent identifier (`persistence-adapter#{words}`); neither is ever reused, and a removed case leaves its identifier retired. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Base Cases

| Identifier | UUID | Case |
| --- | --- | --- |
| `persistence-adapter#asserts-condition-expressions-literally` | `7a6c8e01-4f13-4997-9031-f5da328e4053` | Each documented condition expression is asserted literally, bindings to the principal included, never paraphrased |
| `persistence-adapter#store-enforces-write-condition` | `bc0b3987-8592-4ace-81de-c7e5c492b87c` | Integration: a write that violates its condition fails against a real or local store and leaves state unchanged; the write that complies succeeds and matches the schema |
| `persistence-adapter#maps-domain-and-item-both-ways` | `8ff297f9-0326-4813-bb5a-31f73fa93972` | Mapping from the domain to the item and back is complete in both directions, and faithful to type for sets, numbers and absent values |
| `persistence-adapter#builds-exact-keys` | `a0b6a624-39fd-4b08-ad59-03185b632666` | Partition, sort and index keys match the schema exactly, for representative identifiers and for identifiers at the boundaries |
| `persistence-adapter#translates-store-errors-to-domain-errors` | `8b8f0491-b158-4318-83d9-d759e03e66a7` | A failed condition or a store error becomes the documented domain error; an SDK exception never leaves the adapter as it is |

### Variants

None in the core. Cases that hold for one datastore are in the section keyed to its facet.

### Extensions

`pattern:test-extension-concurrency` when conditional writes decide races. A paged query takes an extension not yet written, and is escalated (`pattern:deriving-required-test-cases`).

### Acceptable Survivors

Message formatting only. A survivor in a key format, a condition or an attribute name is never acceptable.

## When the Datastore Is DynamoDB

This section holds only where the facet `datastore-dynamodb` is in force for the store the unit reads or writes; it becomes a conditional part keyed to that facet once this engine holds conditional parts (`backlog:condition-sections-become-conditional-parts`). Its cases add to the base cases.

| Identifier | UUID | Case |
| --- | --- | --- |
| `persistence-adapter#updates-only-documented-attributes` | `c36e4149-18cd-40f5-8800-9b52dc5f58e9` | An update touches only the documented attributes, and every other attribute survives unchanged |
| `persistence-adapter#filters-reads-to-item-type` | `d218f5b8-7d62-4c96-9181-011ea968537d` | A read filters to the intended item type by its key prefix, and never returns items of other types stored beside it |

`persistence-adapter#filters-reads-to-item-type` applies where the table holds several item types (a single-table design).

## Example

Illustrative only: the YAML shows which cases the rules select for one unit, and is not a format this pattern prescribes for recording that selection.

A library's unit that writes a hold on a book, on condition that no active hold for the same member and book exists:

```yaml
unit: write-hold
case_set: case-set-persistence-adapter
required_cases:
  - persistence-adapter#builds-exact-keys
  - persistence-adapter#asserts-condition-expressions-literally
  - persistence-adapter#maps-domain-and-item-both-ways
  - persistence-adapter#translates-store-errors-to-domain-errors
  - persistence-adapter#store-enforces-write-condition
extensions: [test-extension-concurrency]
```

Where the facet `datastore-dynamodb` is in force for a table of several item types, the unit also takes `persistence-adapter#filters-reads-to-item-type` and `persistence-adapter#updates-only-documented-attributes` (§ When the Datastore Is DynamoDB).

## Conformance Question

> Does the unit's test specification hold every base case (`persistence-adapter#store-enforces-write-condition` as an integration test), the cases of the section for its datastore's facet where one exists, and each extension whose trigger the unit meets?
