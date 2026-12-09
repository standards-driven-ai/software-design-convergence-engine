---
decision_uuid: 2fefa4a4-da93-4d90-91af-c91c571e8263
decision_slug: 2026-11-27-interfaces-and-naming
title: "Interfaces name every input, and names describe themselves"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Interfaces name every input, and names describe themselves

## Challenge Statement

A design names its responsibilities, record fields, external contracts and test cases, and states what each responsibility takes and returns (`decision:2026-11-27-what-design-produces`). If two designers may name things differently or pass an opaque bag where another lists fields, the inventory diverges even when the decomposition agrees. Function names are a harder case: they shift by language, yet a design that leaves them to each implementer leaves a place where implementations differ. The second comparison trial of design detail (2026-12-02) led to a proposal that a design give each function a language-neutral id, built by rule from names the design already owns, while spelling stays per language.

## Decision

A design gives each function a language-neutral id built by rule from its responsibility type and the design's own names, and fixes the names of data fields and results; the stack adapter owns spelling by fixed rule. Every id, name and interface the design fixes follows the rules for explicit interfaces and self-describing names. The rules: `guideline:interfaces-and-naming`.

## Rationale

A design does not fix spelling or parameter order because they shift with the language a design is implemented in, and a design expresses a coherent design for convergent implementations, not a pseudo coding language. That reason does not hold for the names themselves: a field, a result or a responsibility already has a name in the design, and a language-neutral id built by rule from it keeps one home for that name. Ids from the design remove a place where implementations could differ, while the stack adapter keeps what genuinely varies by language. This is a design argument, not a measured finding: naming templates owned by the implementation standards alone reached 0.91 agreement, and the gap to full agreement was one session disagreeing about which units exist, not about names. Templates alone need nothing from the design, but a function's name would then depend on the language's package, so moving a design to another stack could change it.

Names and interfaces are where two designs that agree on decomposition can still differ: one designer passes an opaque bag where another lists fields, or names the same thing two ways. Both rule sets remove those choices, which is what the precision test asks, and they make a design readable without a glossary or a person to ask. Explicit, typed inputs also show at the signature what is required, so a missing field is caught where it is passed rather than where it is used.

Some of the naming rules are not specific to software: the self-description test, verbosity when it aids understanding, and industry terms only when they fit apply to anything named. Those belong in a shared naming package, included by default when no other is chosen. That package does not exist yet, and designs cannot wait for it without naming by no rule at all, so the rules are stated here now and the shared lines move when the package exists.

**When to revisit:** when a second stack shows an id cannot be spelled by rule in its language; when the type definitions' id rules are written and tested; when ids in the design and templates in the implementation standards are compared directly; when the planned shared naming package exists. The self-description test, "verbose when it aids understanding" and "industry terms only when they genuinely fit" are shared beyond software and belong in that package; this Decision then cites it for them.

## Options Considered

### Language-neutral ids in the design; spelling in the stack adapter (chosen)

**Advantages**

- One home for every name the design already owns; ids do not depend on a language.
- The reason names were kept out of a design, that they shift by language, still holds where it applies: spelling and parameter order.
- Check C11 can compare ids directly.

**Disadvantages**

- Not shown by the runs to converge better than templates in the implementation standards.
- Depends on type definitions carrying id rules, which are not yet written.

### Naming templates in the implementation standards only

**Advantages**

- No names in the design; measured at 0.91.

**Disadvantages**

- A function's name depends on the language's package, so moving a design to another stack can change it.
- Names the design already owns are derived a second time elsewhere, so two homes can disagree.

### State the naming rules here (chosen)

**Advantages**

- In force with Design's first standards, so every design names by the same rules from the start.
- Removes a source of divergence that decomposition alone leaves open.

**Disadvantages**

- Some naming rules are shared beyond software and must later move to a shared naming package, leaving two homes for a while.

### Wait for a shared naming package

**Advantages**

- One home across engines from the start.

**Disadvantages**

- No such package exists yet; designs would name without rules meanwhile, and diverge.

## Consequences

- Type definitions, when written, carry an id rule for each product (`backlog:define-responsibilities`).
- Check C11 (`decision:2026-11-27-design-checks`) compares ids as part of the derived inventory.
- The three naming lines named under § When to revisit move to the shared naming package when it exists; the rest stay here.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
