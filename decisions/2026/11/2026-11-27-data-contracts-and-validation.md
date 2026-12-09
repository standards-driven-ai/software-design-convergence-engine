---
decision_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8
decision_slug: 2026-11-27-data-contracts-and-validation
title: "Data, contracts and validation follow one set of rules at every boundary"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Data, contracts and validation follow one set of rules at every boundary

## Challenge Statement

A technical design fixes record shapes, external contracts and validation (`decision:2026-11-27-what-design-produces`, parts 6–8). Each is a place where two designers could choose differently, and where a wrong choice is costly to undo once data persists or a contract has callers.

## Decision

Every boundary of a design follows one set of rules, drawn from established engineering practice: validation at the boundary in a fixed order that stops at the first failure and rejects rather than coerces; data modelled for the domain, kept with its history, race-free and schema-versioned; full numeric precision rounded once at a boundary; contract-first, resource-oriented HTTP contracts with one error envelope; and events as typed, past-tense facts that every consumer subscribes to itself. The rules: `guideline:data-contracts-and-validation`.

## Rationale

Boundaries are where a design's choices are most expensive to undo: persisted data and published contracts outlive the code that first wrote them, and every caller depends on them. Each line here removes a choice from the designer and the implementer, so two designs of the same use case validate, store and expose data the same way, and each is stated once, so a reviewer can test a design against it. Fixing these rules at design time is cheaper than discovering a disagreement once data has been written or a contract has callers.

What counts as a present request field decides which failure a client sees for an empty field, so it is stated once here rather than in every design. Reading an empty string as present follows the rule that absence is not zero: an empty string is not made a sentinel for absence. A contract that needs an empty string to mean absent states that as behaviour.

The three areas share validation: a contract states what a boundary accepts, the data rules state what is stored, and the validation rules connect the two. Keeping them in one Decision gives a design one place for its boundary rules and avoids restating validation in each area. The cost is a long Decision, which may split as each area grows standards of its own.

**When to revisit:** when a project's tech stack (`guideline:stack-selection`) makes a line impractical; when a contract style other than HTTP and events is needed; when an empty-string field needs to mean absent for a contract.

## Options Considered

### One Decision covering validation, data and contracts (chosen)

**Advantages**

- One place for a design's boundary rules; the areas share validation without restating it.
- Every boundary choice is fixed before data persists or a contract gains callers.

**Disadvantages**

- A long Decision; may split as each area grows its own standards.

### A Decision per area

**Advantages**

- Each area revised independently.

**Disadvantages**

- Validation would be cited from each, or restated, and restated copies drift.

## Consequences

- Language-level mechanics (decimal types, schema libraries) are left to whoever builds against the design.
- Delivery rules (static export, search metadata, hosting portability) are standards. Each project selects its delivery process as a standard coherent with its stack and goals; the standards to select from come with the layer defaults (`backlog:layer-defaults-for-the-first-products`).

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
