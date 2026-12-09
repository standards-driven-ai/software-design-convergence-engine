---
guideline_uuid: 373a1d37-8f09-4b26-acf5-0eb4bb143cf8
guideline_slug: test-specifications
title: "Unit and Integration Test Specifications"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---

# Unit and Integration Test Specifications

How a design specifies its tests, part 12 of `pattern:technical-design-parts`: which cases go to a unit specification and which to an integration specification, what each holds, how they are authored, and how they are kept current. It extends `guideline:technical-design` § Test cases, which already holds that cases are data in the design, carry an id, come from case templates crossed with the criteria and give each test its name; what follows adds only the split into unit and integration specifications, their contents, authoring and upkeep, and leaves the form of the case data to that section's trial. How the implementation writes tests from them is `software-implementation-convergence-engine:guideline:testing`. Read it when writing or changing a design element, a criterion, a case set or a validation rule. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Cases Are Derived Once and Consumed As Written

- Test cases are derived at design time and committed as specifications. Implementers take them one for one, name each test from its case's id (`guideline:technical-design` § Test cases, item 4), and never add, drop or reinterpret a case.
- An implementer who thinks a case is wrong, or that one is missing, raises it, and the specification is corrected before the tests are (`guideline:technical-design` § Test cases, item 7). No case is skipped without saying so.
- Identifiers are permanent: a specification's `UT-` or `IT-` case is never renumbered, and a removed case leaves a gap; a case set's cases keep their UUID and word identifier for good.

## Two Kinds of Specification

### Unit Test Specification

One for each design element. It holds:

- the classification: the case set, the variant, the extensions and, for an endpoint, the authentication declaration (`pattern:deriving-required-test-cases`);
- cases numbered `UT-1`, `UT-2` and so on, each with its sources (case-set case identifiers, the validation rules it exercises and the acceptance criteria it proves, each rule and criterion to be a typed reference rather than named in prose) and one observable behaviour written as Given, When, Then, which on a failure path includes what must not have happened;
- an Out of Scope list naming the integration concerns that cover the element's joins.

### Integration Test Specification

One for each integration concern: a flow that can be proven only across the boundaries of components. It holds:

- its participants, which are the authoritative statement of who takes part;
- cases numbered `IT-1`, `IT-2` and so on, each tagged with one scope from `registry:integration-test-scopes` and stating what it proves (its sources as typed references, as in a unit case), its setup in terms of the product, numbered steps, and assertions that include what must not have happened.

## What Belongs in Integration

- Anything whose truth lives in a join goes to an integration specification: conditions the store enforces, events observed through the bus, propagation into read models and projections, criteria that span services, required security verifications, and behaviour across a network boundary or infrastructure.
- Integration specifications stay outside any one service, because they span several. The participant where a cross-service case's steps begin implements that case, using the other participants' fixtures, unless the case says otherwise.

## Authoring

1. Run steps 1 to 4 of `pattern:deriving-required-test-cases`.
2. Take every input field's rules from the design's validation rules (`pattern:technical-design-parts` § Shape, part 8); a field with no rule there is given its rules first.
3. Split the cases that run in one process from the cases for a join. Where a join fits no existing concern, create a new concern rather than stretching one.
4. Cross-check that every applicable case identifier, every field rule and every criterion is cited at least once across the two specifications.

## Keeping Specifications Current

- A specification is derived, so whenever one of its inputs changes (the element, a criterion it cites, a case set, a validation rule), every specification that cites the input is derived again in the same change, with cases added, revised or retired. A change of behaviour that leaves a specification or a criterion asserting the old rule is drift, and the design is not offered for ratification with it.
- This reaches the values in a case: when an input a case fixes, or a default it relies on, changes, its expected and golden results are computed again in the same change.
- A specification whose required cases change is a new version; a refreshed citation is changed in place.

## Execution Stays Out

A pipeline selects integration cases by scope and participants only. Nothing in a specification presumes how a runner behaves, in what sequence cases run, or which fixtures they share.
