---
decision_uuid: b5fd20a5-193c-4eb4-b9c4-388072bca904
decision_slug: 2026-11-27-design-boundary
title: "Software Design's side of its boundaries"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [repository-structure]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Software Design's side of its boundaries

## Challenge Statement

Each engine states its own boundaries, in its own records and in its manifest's `bounds` field, and tools check engines for overlap; no engine cites another (kernel `decision:2026-11-26-engines-cite-only-the-kernel-and-selected-standards`). Three points sit on this engine's boundary: that designing software and implementing it are separate; who owns migrations; and how a visual identity is realized in software. The manifest's `bounds` field is not yet in the kernel.

## Decision

Design produces technical-design; takes in a use case, a gap reported by implementation, and requests that do not come from product requirements; owns the technical design of software systems, their infrastructure and user experience, migration plans, each project's stack, the realization of a visual identity in software, and its own records; and does not own writing, building, deploying or running code, a visual identity or its primitive values, or the use case itself. It declares no record or action kinds of its own yet. The boundary in full: `guideline:boundaries-and-intake` § Design's Side of Its Boundaries.

## Rationale

Boundaries exist so that no two engines contend for the same work. Each side is stated here, without naming any other engine, as the kernel's ruling on boundaries requires; overlap is left to the tools that compare engines' sides.

Designing and implementing are separate because they are different kinds of work, with different results, ratifiers and guardrails, and each engine keeps a single responsibility. Keeping them together would make engines multi-phase and add a new problem, deciding when a piece of work needs both phases. A handoff also suits designs that are not implemented at once: a ratified design can wait or be implemented in parts, which is easier to manage when the design is a record handed over. The name "Software Design" was chosen for the engine on preference; no further reason bears on it.

Design owns migration plans and the implementing side fulfils them. Owning the plan lets a design be staged as pending a migration, while the irreversible act of running it stays outside an engine that only produces records.

Ownership of visual work follows the scope of the result, so that the two owners never contend: what must look the same in every medium is a source (a visual identity, its master artwork and primitive values), and how it appears in software is realization. A visual identity's owner may not know how images must be prepared for software, so Design realizes it, and Design can make the software's own icons when it needs them. When a supplied source fails in software, for contrast or legibility, Design reports it to the source's owner rather than overriding it.

Infrastructure is part of the design, stated without naming a tool, so the design stays independent of any one infrastructure-as-code product and its code is generated at implementation. Stack selection and the design of the ecosystem's own tooling are Design's alone, because they are design decisions that every implementation then follows.

**When to revisit:** when the kernel's `bounds` field is designed (this Decision fills it); when a case arises where whoever implements a design needs to choose the migration approach; when a supplied visual source repeatedly fails in software.

## Options Considered

### State Design's side only (chosen)

**Advantages**

- No citation of another engine; overlap is left to tools, as the kernel requires.
- Each line of ownership follows what drives the work, so no two owners contend for it.
- Design and implementation keep one responsibility each, with their own checks and guardrails, and a design can be staged or implemented in parts.

**Disadvantages**

- A gap between two engines' sides is caught only when the overlap check exists.

### Record the shared boundary in this engine

**Advantages**

- One record shows both sides.

**Disadvantages**

- Names other engines, against the kernel ruling.

### One engine that designs and implements

**Advantages**

- No handoff between design and code.

**Disadvantages**

- Mixes two kinds of work with different guardrails in one engine, and makes it multi-phase.
- Adds the problem of deciding when work needs both phases.
- A design that is not implemented at once has no record of its own to hold it.

## Consequences

- When the kernel's manifest carries `bounds`, `engine.yaml` takes these values: produced result kinds technical-design; owned record kinds as above; `action_kinds` empty.
- `engine_purpose` names no other engine.
- Infrastructure is part of the design (§ Owns): the design states what the infrastructure is, without naming any infrastructure-as-code tool; its code is generated when the design is implemented.
- Stack selection and the design of self-made tooling are Design's alone.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
