---
guideline_uuid: 53089c73-9b7c-4041-a48e-213ffd09073f
guideline_slug: design-principles
title: "Design Principles"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: f4b89f54-64ec-4117-8323-3c816bca766c, record_title: "Designs separate responsibilities by owner, share by intent, and build only what a confirmed need requires"}
---

# Design Principles

How a design separates responsibilities, shares by intent, builds only what a confirmed need requires, and conforms to the standards. Read it before shaping any part of a design. Why: `decision:2026-11-27-design-principles`.

## Separation of concerns

- The unit of separation is the responsibility: one named kind of work, defined once, assigned to exactly one layer.
- Ownership follows what changes it. An artifact belongs to the party whose change cadence drives it; when contested, ask what event forces it to change and who authors that event.
- A vocabulary is defined once. Behavioural rules (access control, lifecycle, routing) are different knowledge, owned by the component that owns the behaviour.
- Receiving and processing are separate: ingress reports what an outside party said; the domain does its own work and announces its own facts.
- Presentation is computed at the boundary on the way out, never persisted and never fed back into computation.
- Authorization lives in the handler, not the data.

## DRY of intent

- Two things share a home only when one change would keep driving both. Duplication is correct when the same change would not necessarily drive both copies.
- Converging triggers are named: shared orchestrator, shared library, or distinct implementations.
- One routing function when the work is practically identical; separate handlers when code or responsibilities would diverge.
- Validation is not duplicated: it happens once, at the boundary.
- A third-party package used in several places is wrapped in one function of our own that states our intent, so a switch or change touches one function; a package used once is called directly (`guideline:function-layers` § Third-party packages).

## Least surprise

A design does what a reader of its names and contracts expects, and follows the precedent a reader would expect to find.

## YAGNI with intent capture

- Design for confirmed consumers only.
- Deferred scope records its defined target, the trigger that reopens it and the known gap meanwhile, with a tripwire where tooling exists.
- Macro-services are highly recommended when working with agents; a project may elect against them, and the line does not apply to every tech stack. Extract a micro-service only with a clear return, and record extraction seams in advance.

## Correct architecture and standards

- When a shortcut and the correct design compete, choose the correct design, weighing operational surfaces, consistency surfaces and standing cost at full cost.
- Check before inventing: confirm a mechanism, pattern, name or location does not already exist.
- Follow the standard in force or state the deviation in the design; test a standard's structural preconditions before applying it to a new case.
- When no existing pattern or standard fits, the design raises the question to the ratifier rather than inventing a pattern in place; the answer becomes a standard so the same decision is not made twice.
- Designs conform to standards, never the reverse; deployed state is evidence of drift, not authority.

## Vendor independence

The manual path is complete on its own and integrations are additive; vendor identity appears in no domain name, path or contract, only in provenance fields.
