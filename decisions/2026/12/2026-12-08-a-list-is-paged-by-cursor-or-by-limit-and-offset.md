---
decision_uuid: 917b6201-88fd-4935-93bd-f2c84601b146
decision_slug: 2026-12-08-a-list-is-paged-by-cursor-or-by-limit-and-offset
title: "A paged list uses cursor pagination or limit and offset, each under its own condition"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
extends:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary", section: Decision}
---

# A paged list uses cursor pagination or limit and offset, each under its own condition

## Challenge Statement

`guideline:data-contracts-and-validation` § HTTP contracts named cursor pagination as the only way to page a list. Some lists are better served by limit and offset: a client that jumps to a numbered page, or shows a total, needs an offset, and a small list in a stable order gains nothing from a cursor. Stating one style as the only one would force a design to break the standard, or to give a client a cursor it cannot use.

## Decision

Two paging styles are supported, chosen per list and stated in its contract: the two facets of the facet type `paging-style`, `paging-style-cursor` and `paging-style-limit-offset` (the technology-facets standard module's facets, under {record_kind: decision, record_uuid: df847286-65f2-4dd6-a712-08a1250dc7d0, record_title: "Technology standards keep a core that assumes no facet, and the facets they key conditional parts to are defined in one module"}). Each facet's rules sit in their own section of `guideline:data-contracts-and-validation`, headed for the facet, so each can become a conditional part keyed to it once this engine holds conditional parts (`backlog:condition-sections-become-conditional-parts`). A list that is not paged states its bound. The rule that decimals cross JSON as strings moves the same way into a section for the facet `payload-format-json`, and the core rule states only that decimals cross every boundary without loss of precision.

## Rationale

The two styles serve different needs. A cursor keeps pages stable while the list changes and suits large or growing lists. Limit and offset lets a client address any page directly and is simple for small lists in a stable order. Keeping each in its own section keeps the rules for one style from leaking into a list that uses the other, and lets each become a conditional part keyed to its facet without rewriting the guideline.

**When to revisit:** when this engine holds conditional parts, and the two sections move into parts keyed to their facets; when a list needs a third style, such as keyset pagination exposed to the client.

## Options Considered

### Both styles, each under its own condition (chosen)

**Advantages**

- Each list gets the style that suits its clients.
- Each style's rules can be lifted out as a conditional part keyed to its facet.

**Disadvantages**

- Two sets of rules to keep, and a choice for each list.

### Cursor pagination only

**Advantages**

- One style everywhere.

**Disadvantages**

- A client that needs numbered pages or direct access cannot get it.

## Consequences

- A list's contract states its paging style, or its bound when it is not paged.
- A contract whose payload format is not JSON keeps the core precision rule without inheriting a JSON-only one.
- The pagination test extension, when written, holds cases for each paging-style facet (`backlog:case-sets-not-yet-written`).

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
