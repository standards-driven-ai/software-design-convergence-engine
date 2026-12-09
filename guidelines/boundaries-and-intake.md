---
guideline_uuid: 57d55eb8-6170-4b45-94ae-a8dd24bfde3d
guideline_slug: boundaries-and-intake
title: "Design's Boundaries and Intake"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: b5fd20a5-193c-4eb4-b9c4-388072bca904, record_title: "Software Design's side of its boundaries"}
  - {record_kind: decision, record_uuid: 4f2070d7-d1b0-436f-9630-8da240928a15, record_title: "Design takes in a use case that meets its intake requirements, whoever made or supplied it"}
  - {record_kind: decision, record_uuid: 433ae0f9-8d3c-4734-96d8-887cace9b3e7, record_title: "Validation runs in its fixed order and reports every failure it can determine"}
---

# Design's Boundaries and Intake

What this engine produces, takes in and owns, and how it takes in a use case or another input. Read it before taking on a request, to tell whether it belongs here and whether its input can be accepted. Why: `decision:2026-11-27-design-boundary` and `decision:2026-11-27-taking-in-a-use-case`.

## Design's Side of Its Boundaries

**Produces:** technical-design (`guideline:technical-design`).

**Takes in** (§ Taking In a Use Case): `use-case`, its main input, made by any maker or supplied by a person; a gap reported by implementation; and requests that do not come from product requirements, such as tech debt, through the planned kernel request record.

**Owns:**

- the technical design of software systems: services, clients and the platform they run on, including their infrastructure, and user experience and interface for every aspect of software;
- migration patterns, and the migration plan within each design that needs one; writing and rehearsing migration code, and running it in production, are not Design's;
- the selection of each project's tech stack, entirely (`guideline:stack-selection`);
- the technical design of any tooling this ecosystem creates for itself;
- the realization of a visual identity in software: placement, sizes, accessible names, the image convention, the icon sets each platform requires, and semantic and component tokens mapped to primitive values; and the software's own icons;
- this engine's standards, Decisions, registries and backlog.

**Does not own:**

- writing code (infrastructure code included), building, deploying or running software, or running migrations;
- a visual identity, master artwork, or primitive token values; where Design needs them and none is supplied, they are supplied by a person with their origin recorded, and Design does not draft brand-wide visuals;
- the use case itself: its requirements stay with its maker or supplier.

**Owned record kinds:** the kernel's (Decision, backlog item, registry), until this engine declares its own.

**Action kinds:** none. Design's work produces records; it acts on nothing outside its repository.

**A contrast or legibility failure** found when realizing a supplied visual identity is a finding for the source's owner, not an override by Design.

## Taking In a Use Case

**Design takes in a `use-case` result**, its main input. It may come from any maker, or be supplied by a person. A supplied use case records that a person supplied it and which member, by a reference to the member's UUID, never by name or contact detail, in the field the kernel's supplied-result mechanism defines.

**Other inputs:**

- **A gap reported by implementation.** Whoever implements a design may report a gap the design missed. Design addresses the gap and, in the same change, updates its standards so the gap is not missed again.
- **A request that does not come from product requirements.** Tech debt and other such changes may come to Design directly as requests, through the planned kernel request record.

**A new kind of input** is added to this guideline when one first arrives.

### Intake requirements

Until the shared definition replaces them, a use case is accepted only when it has:

1. an identifier (its UUID), so the design can cite it: by the UUID and the merged commit it was read at, never by a stored version number, in the kernel's citation form (the kernel's `guidelines/versioning.md` § Citations). A use case changed in the same request is cited by that request's Change instead; its number is worked out for display only;
2. its actor or actors and the outcome they seek;
3. numbered acceptance criteria, each testable and each citing where the requirement came from;
4. the feature elements it covers, or enough that each criterion maps to one;
5. its stated constraints and exclusions (what it is not);
6. its origin, as above.

An unpinned use case is read as conforming to `use-case` `0.1.0`.

### Intake order

Intake checks run in a fixed order: presence, type, format, domain, cross-field, then business rules. They report every failure they can determine, not only the first; a check that depends on an earlier one passing is skipped when the earlier one fails (`guideline:data-contracts-and-validation` § Validation).

### Reject, don't coerce

A use case that fails intake is returned naming each requirement it misses; Design does not repair it silently. A use case that passes but leaves a point open gets an open question in the design, never an invented answer.

### Self-check, then ask

Before asking whoever owns the use case, Design answers each question from the use case, the standards and its own records; a question an existing owner answers is a lookup.
