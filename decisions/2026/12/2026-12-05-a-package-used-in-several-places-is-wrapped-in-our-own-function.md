---
decision_uuid: 47533aa4-9e48-4d40-b012-6436bb61fe68
decision_slug: 2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function
title: "A design wraps a third-party package used in several places in one function of our own that states our intent"
record_schema_version: 1
scope: repository
decided_on: 2026-12-05
concerns: [repository-structure]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# A design wraps a third-party package used in several places in one function of our own that states our intent

## Challenge Statement

`decision:2026-11-27-layered-function-architecture` said an atomic function depends only on domain constants and types and the standard library. Nothing said where a design places the use of a third-party package, or when uses of one are gathered behind a function of ours. A design fixes every function and edge (`decision:2026-11-27-what-design-produces`), so without a rule one designer gives every function that needs a package its own call to it and another wraps it everywhere: two designs of the same use case differ, and a change to the package touches as many functions as call it.

## Decision

No rule limits an atomic function to the standard library. A third-party package used once may be called directly; once it is used in several places, the design wraps it in one function of our own, at the atomic or composed layer, whose id, name and parameters state our intent. Nothing is wrapped for its own sake or replicated, and a vendor's service stays behind its provider adapter whatever the number of uses. The rules: `guideline:function-layers` § Third-party packages.

## Rationale

Single responsibility and DRY of intent are the main reasons for layered functions: with both, a design declares its intent, absorbs change, and yields code that is maintainable, composable, extensible, reusable and testable. A third-party package used in several places is a shared intent that will keep those places changing together, so the intent gets one home (`decision:2026-11-27-design-principles` § DRY of intent): a function of ours, named and parameterized for what we mean by the call, so that a switch of package or a change in its interface touches that one function. A package used once has no second caller to share with, so a wrapper there would be built for a hypothetical consumer (§ YAGNI with intent capture). The wrapper is a responsibility of its own, assigned to one layer, so the decomposition places it like any other and two designers place it the same way.

Limiting atomic functions to the standard library would be a mechanical check, but it serves no intent: it would move a third-party call out of the atomic layer for no reason of design. Wrapping every package would be uniform, but a wrapper that only renames a call states nothing of ours, and one that re-implements the package duplicates it; both are wrapping for its own sake. The chosen rule costs one change to the design's edges when a package gains its second use, which is the moment the shared intent appears.

A vendor's service is the exception that already has its own rule: it stays behind its provider adapter whatever the number of uses, because that rule serves vendor independence, a different intent.

**When to revisit:** when two designs of the same use case disagree on when a package counts as used in several places; when a wrapper is found that states no intent beyond the package's own call.

## Options Considered

### Call once directly; wrap once used in several places (chosen)

**Advantages**

- A switch or change to a package touches one function.
- The wrapper states our intent in its id, name and parameters, so the design says what it means rather than which package it uses.
- No wrapper exists that no second function needs.
- The wrapper is placed by the same layer rules as every other responsibility.

**Disadvantages**

- A second use of a package moves the first function onto the wrapper, changing the design's edges.
- "Several places" needs a reading; this Decision reads it as more than one function of the design.

### Atomic functions depend only on the standard library

**Advantages**

- A mechanical check.

**Disadvantages**

- Serves no intent: it moves a third-party call out of the atomic layer for no reason of design.

### Wrap every third-party package

**Advantages**

- Uniform.

**Disadvantages**

- Wrapping for its own sake: a package used once gains a function that states nothing new.
- Invites wrappers that only rename a call, or that re-implement what the package does.

## Consequences

- `decision:2026-11-27-layered-function-architecture` no longer names the standard library in its edge list.
- A design's inventory holds one wrapper per package used in several places, at the atomic or composed layer.
- The implementation side records the same rule for code.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
