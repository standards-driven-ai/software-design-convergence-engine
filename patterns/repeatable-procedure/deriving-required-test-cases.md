---
pattern_uuid: b1273a9b-3285-481f-bb38-a63bab7d82c2
pattern_slug: deriving-required-test-cases
title: "Deriving a Unit's Required Test Cases"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Deriving a Unit's Required Test Cases

## Applies To

The steps a designer follows to work out the test cases one unit must have, before its test specification is written (`guideline:test-specifications`). The inputs are the unit, its layer (`registry:function-layers`), the design element that specifies it, the element's use cases and their acceptance criteria, the case sets of the `test-case-set` type (`registry:pattern-types`), and the design's validation rules for each boundary (`pattern:technical-design-parts` § Shape, part 8). Two people who follow it on the same inputs produce the same list of cases. Where a step cannot be completed, the designer escalates and never guesses. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Steps

1. **Classify the unit into exactly one case set.**
   - By the kind of element: an endpoint's handler takes `pattern:case-set-api-endpoint-handler`; a consumer of events, `pattern:case-set-event-consumer`; a record schema's reads and writes, `pattern:case-set-persistence-adapter`; the publishing of one event type, `pattern:case-set-event-publisher`.
   - Otherwise, by the unit's layer and the shape of its code: an `atomic-pure` unit, `pattern:case-set-pure-function`; a `composed` unit that coordinates others with no policy or I/O, `pattern:case-set-orchestration-function`; an `atomic-effect` unit that reads or writes a store, `pattern:case-set-persistence-adapter`; one that publishes an event, `pattern:case-set-event-publisher`.
   - A unit that calls another service or a third party and waits for its answer, or a gateway authorizer, falls in a category whose case set is not yet written (`backlog:case-sets-not-yet-written`): escalate.
   - No match, or two matches equally plausible: escalate.
2. **Select at most one variant**, by the case set's own selection rules, read from the element's documented properties. Two variants matching, or none where the set requires one: escalate.
3. **Attach every extension whose trigger holds**, reading the trigger from documented properties, never inferring it from code: a conditional write attaches `pattern:test-extension-concurrency`; at-least-once delivery or documented client retries, `pattern:test-extension-idempotency`. A declared retry policy of the unit's own, or a result in pages, triggers an extension not yet written: escalate.
4. **Derive the cases.**
   - Every base, variant and extension case. A case that does not apply is satisfied only where the set marks it conditional; otherwise escalate.
   - For each boundary the unit validates, the negative cases its validation rules require for each field, taken from the design's validation rules (to be a typed reference to them).
   - For each criterion the unit carries, at least one case that asserts its outcome. A criterion that spans units yields a case in each unit for its own part, and an integration case for the join.
5. **Emit the cases.** Cases that run in one process go into the element's unit test specification; cases for a join go into the integration concern that owns it. Every case cites the case identifiers it satisfies, and every case identifier that applies is cited by at least one case.

### When to Escalate

- No category fits, or several do.
- The case set or extension is not yet written.
- The variant is ambiguous.
- A case that is not marked conditional does not apply.
- Behaviour that should rest on a use case has none, or the use case's criteria are missing.
- A criterion is carried by no unit.
- The criteria, the element and the validation rules disagree.

Each escalation names the unit and its element, the step that could not be completed, the options weighed, and the answer that would let the work continue; an escalation the design cannot settle is an open question (`pattern:technical-design-parts` § Shape, part 14). No partial suite is written meanwhile: a unit with no tests is visible, and one that looks half tested is not.

## Example

A library's endpoint that places a hold, whose handler calls a validation unit and a conditional write:

1. The handler is an endpoint's, so it takes the endpoint handler set; the conditional write is an `atomic-effect` unit that writes a store, so it takes the persistence adapter set.
2. The route is a POST, so the endpoint takes the `mutating` variant; the facet `datastore-dynamodb` is in force for a table of several item types, so the write also takes the cases of the persistence adapter's section for that facet.
3. The write is conditional, so concurrency attaches to it and to the route; the route's clients are documented as retrying, so idempotency attaches to the route.
4. The route has no authentication, so the endpoint takes every base case except the two held in its facet section for a gateway authorizer, the `mutating` cases that apply (no value of a hold must be unique, so not the unique-value case) and the cases of both extensions that apply; the write takes every base case, both cases of the persistence adapter's `datastore-dynamodb` section and every concurrency case; the negatives the validation rules require for each request field; and one case for each criterion the handler carries.
5. `persistence-adapter#fails-condition-violating-write-against-store` for the write, which needs a real store, goes to the integration concern for holds; everything else goes into the endpoint's unit test specification, each case citing its case identifiers.

## Conformance Question

> Does every case in the unit's specifications cite the case identifiers it satisfies, is every applicable case identifier of its one case set, its one variant and each triggered extension cited by at least one case, and was every step that could not be completed escalated rather than guessed?
