---
decision_uuid: ab372859-1720-4ed0-9397-d1b352de82de
decision_slug: 2026-12-04-complete-typed-steps-expanded-by-design
title: "Working principle: a design lists every step that carries behaviour as a typed line, expanded by type definitions"
record_schema_version: 1
scope: repository
decided_on: 2026-12-04
concerns: [documentation]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Working principle: a design lists every step that carries behaviour as a typed line, expanded by type definitions

## Challenge Statement

`decision:2026-11-27-what-design-produces` (part 3) asks every design for a responsibility inventory "down to the lowest level each needs", and a first pass at defining responsibilities proposed that Design write that inventory by hand to atomic depth. That proposal was reopened, to be reconsidered against the goal: full test coverage and convergent implementation of behaviour and results, with code that does not churn when its behaviour does not change. A second comparison trial of design detail (2026-12-02) ran 43 agent sessions on two small service-style use cases. Behaviour converged at every level of detail; the same function names and signatures every time needed three things together: a closed inventory, naming rules, and a complete list of the steps that carry behaviour. A hand-written list of every function converged as well, at four to five times the design text. Without a stated principle, the design-format work (`backlog:define-responsibilities`) and the trials that test it have no direction.

## Decision

Adopted as a working principle for service-style function code, not a ratified standard, subject to the trials named under **When to revisit**: a design lists every step that carries behaviour as one typed line, type definitions say what each type produces, Design expands the lines into the inventory before ratification, and no atomic inventory is written by hand. The closed inventory is ruled now. Until a later Decision ratifies the design format, the ratified parts of a design apply unchanged. The principle, its scope and how it fits the composed-function rule: `guideline:technical-design` § Working principle: typed steps.

## Rationale

The goal is full test coverage and convergent behaviour and results, with code that does not churn when behaviour does not change. The trial measured how much a design must say to reach that. Designs with a complete list of typed steps, six lines each, reached full agreement on function names and signatures, on the trial use case and on a holdout. A hand-written list of every function reached the same, at four to five times the design text, and rewrote the most tests when the design changed. Behaviour only, with derivation rules, reached 0.46 to 0.80; a partial list of steps let sessions inline the unlisted decision in two of three sessions, because a partial list reads as complete. Naming templates and a closed inventory in the implementation standards alone reached 0.91. Differences below about 0.3 are within the noise of three sessions per arrangement.

Typed steps expanded by type definitions get the agreement of a full inventory from a short design, and the expanded inventory is generated, so it cannot drift from the lines it comes from. Extracting the inventory from the first passing implementation would avoid a type registry, but the first implementer would then be the designer, and ratifying afterwards rarely changes what already passes.

The risks are stated rather than ignored. The type registry is a language to keep up: four gaps appeared on the first unseen use case and a fifth on the first design change. A call graph in the design aids convergence but carries the risk of overspecification that applies to responsibilities generally, which the trials must weigh. The obvious historical comparison, model-driven architecture, is not a fair one: it lived on in other forms, and it failed mostly from friction, people reworking diagrams by hand, a cost agents now carry. Because expansion by Design is untested, the principle directs the work and the trials but does not yet change what a ratified design must hold.

**When to revisit:** after each trial, in order (presentation and build-time types; two use cases over shared records; cases as data; a second model and a changed standard); when Design cannot expand a use case mechanically; when the type registry's upkeep costs more than the convergence it buys.

## Options Considered

### Complete typed steps, expanded by type definitions (chosen, as a working principle)

**Advantages**

- Reached full agreement on names and signatures in every arrangement that had it, from a short design text.
- The inventory is generated, so it cannot drift from the lines it comes from, and code does not churn when behaviour does not change.
- Agents carry the detail of expansion, the friction that sank earlier model-driven approaches.

**Disadvantages**

- The type registry is a language to keep up; gaps appeared on the first unseen use case.
- Expansion by Design is untested, and a call graph in the design risks overspecification.

### Behaviour only, with naming templates and a closed inventory in the implementation standards

**Advantages**

- Nothing about functions in the design; 0.91 agreement.

**Disadvantages**

- Which units exist is still a judgement, and nothing states concurrency.

### A hand-written atomic inventory in every design

**Advantages**

- Full agreement; nothing left to expand.

**Disadvantages**

- A design as long as the code for pure work, and the most rewritten tests on change.

### The inventory extracted from the first passing implementation, then ratified

**Advantages**

- No type registry to keep up.

**Disadvantages**

- The first implementer becomes the designer, and ratifying afterwards rarely changes what already passes.

## Consequences

- `backlog:define-responsibilities` takes this principle as its direction. The fields of a type definition, the expansion mechanism, the syntax of lines and of the generated view, and the case-data form wait for the trials.
- `pattern:technical-design-parts` § Shape, part 3, is unchanged until the design format is ratified.
- The closed inventory and the stop-and-raise rule are ruled now, in `guideline:technical-design` § Who decides.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
