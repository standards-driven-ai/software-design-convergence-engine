---
decision_uuid: 04659aa6-4951-434a-bc83-694b04da7051
decision_slug: 2026-12-08-test-cases-are-derived-from-case-sets
title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [vocabulary, documentation]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
extends:
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph", section: Decision}
---

# A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications

## Challenge Statement

A design holds its test cases as data with ids, produced from case templates crossed with the acceptance criteria (`guideline:technical-design` § Test cases; `pattern:technical-design-parts` § Shape, part 12). Nothing said which templates a given unit takes, how a designer picks them, or where a case whose truth lives in a store or a bus goes. Two designers of the same unit would choose different templates and split cases differently between unit and integration tests, so two implementations would pass different suites; and a case that needs a real store, written as a unit test with a stub, proves nothing about the condition the store enforces.

## Decision

Every unit is classified into exactly one case set, a pattern of a new type, `test-case-set` (`registry:pattern-types`), holding the base cases, each with a UUID and a permanent identifier every unit of its category must be given, the rules that select one variant, the extensions that may attach with each one's trigger, and the surviving mutants acceptable for the category. A designer derives a unit's cases by a fixed procedure (`pattern:deriving-required-test-cases`): classify, select at most one variant, attach every extension whose documented trigger holds, derive the cases with the negatives of the design's validation rules and one case per criterion, and emit them, escalating every step that cannot be completed rather than guessing. Cases that run in one process go to the element's unit test specification; cases whose truth lives in a join go to an integration specification, each case tagged with a scope from `registry:integration-test-scopes`. Specifications are derived again whenever an input changes, in the same change. The rules: `guideline:test-specifications`. The case sets held: an API endpoint handler, a pure function, an orchestration function, a persistence adapter, an event consumer and an event publisher, with the concurrency and idempotency extensions; the categories not yet written are `backlog:case-sets-not-yet-written`.

## Rationale

The precision test asks that independent implementers pass the same test cases (`guideline:technical-design` § The precision test); that holds only if the cases themselves converge. A case set turns "which templates does this unit take" from a judgment into a lookup: the unit's kind and layer pick one set, its documented properties pick the variant and extensions, and the permanent identifiers make each case citable, so a reviewer can tell at once whether a specification is complete. Classifying by the kind of element first and by layer second works without a registry of responsibility types (`backlog:define-responsibilities`), and gives way to it when it exists.

Splitting unit from integration specifications follows the rule that a truth living in an engine is tested where it lives: a condition expression is asserted literally in a unit test, but only a real or local store shows that it holds. Keeping integration specifications outside any one service, selected by scope and participants alone, keeps them runnable by any pipeline without encoding how it runs. Escalating rather than guessing, with no partial suite meanwhile, keeps a unit with missing cases visible.

The case sets join the testing practice this engine shares with the implementation side, which is to move to the standards repository once its layout is ruled (`backlog:shared-layered-function-and-testing-standards`); the form of the case data still waits on its trial (`guideline:technical-design` § Test cases, item 9), and nothing here settles it.

**When to revisit:** when the cases trial settles the case-data form; when the registry of responsibility types is ratified, so step 1 classifies by type; when two designers following the procedure on the same unit derive different cases.

## Options Considered

### Case sets with variants and extensions, derived by a fixed procedure into unit and integration specifications (chosen)

**Advantages**

- Two designers derive the same cases for the same unit, each citing permanent case identifiers.
- A specification's completeness is checkable case by case.
- Cases whose truth lives in a store or a bus are proven there, not with a stub.
- Categories with no case set yet are escalated, not improvised.

**Disadvantages**

- A new type of pattern, and eight patterns to keep.
- Units in categories not yet written wait on an escalation.

### Case templates chosen per design

**Advantages**

- Nothing new to keep; each design fits its templates to its units.

**Disadvantages**

- Two designs of the same unit carry different cases, so implementations pass different suites.

### Cases from the acceptance criteria alone

**Advantages**

- Every case traces to a criterion.

**Disadvantages**

- The cases every unit of a kind needs whatever its criteria (keys, mapping, propagation of failures) are left to chance.

## Consequences

- `registry:pattern-types` is this engine's extension of the kernel's vocabulary, with `test-case-set` its first value.
- Part 12 of a design holds a unit test specification per design element and an integration specification per integration concern.
- A unit that calls another service and waits for it, a gateway authorizer, a unit with a retry policy of its own and a paged result are escalated until their case sets are written.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
