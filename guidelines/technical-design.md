---
guideline_uuid: b320b6b3-e157-4191-b609-f42edecbc854
guideline_slug: technical-design
title: "Technical Design"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: decision, record_uuid: ab372859-1720-4ed0-9397-d1b352de82de, record_title: "Working principle: a design lists every step that carries behaviour as a typed line, expanded by type definitions"}
---

# Technical Design

What a technical design is, what it holds, who decides each class of choice, and how its test cases are specified. Read it before writing, revising or reviewing a technical design. Why: `decision:2026-11-27-what-design-produces` and `decision:2026-12-04-complete-typed-steps-expanded-by-design`.

## A design is of the system overall

A technical design describes the system as a whole, not a point-in-time record of a change from one state to another. Each use case designed builds into the system's design. Whoever implements works out the change from the current state to the designed one, with the overall system design available.

## The precision test

A technical design is finished when independent implementers, given only the design and the standards it cites, would fulfil the same responsibilities, at the same layers, with the same call graph, and pass the same test cases. Anything they could choose differently is either decided in the design or listed in it as an open question.

## The design decides; implementation fulfils

The design makes the decisions. Implementation fulfils them with the variances appropriate to each implementation option, such as a language's spelling and idioms.

## Who decides

| Decision class | Owner |
| --- | --- |
| Stack; contracts; record shapes; failure outcomes; failure precedence across several effects | Design |
| Which responsibilities exist, their layers and edges | Design (lines and type definitions) |
| Whether a caller waits at once, for completion or for a callback; concurrent groups and their join rule; background work | Design |
| Build-time, request-time or client; ordering between asynchronous parties; whether a repeated effect is repeated or reused | Design |
| Order of effects; number of calls (ceiling); staleness, caching, size and time limits | Design |
| Text a client sees; telemetry fields; behaviour on inputs the cases do not list | Design |
| Which named package, where a standard binds one | Design, through the standard |
| Language-neutral ids of functions; names of data fields and results | Design (`guideline:interfaces-and-naming`) |
| Spelling, parameter-order convention, module placement, asynchronous declaration | The stack adapter, by fixed rule |
| Library or hand-written, where the design states only a kind of package | Implementation, under its criteria |
| Concurrency or other performance technique that cannot be observed; algorithm inside the ceilings | Implementation |
| The code change from current state to the design | Implementation |

- **Concurrency.** Design decides any concurrency that can be observed: concurrent groups and how they join, background work, ordering, and whether a caller waits or not. A concurrent group carries its join rule (all complete, or fail fast), a bound and a time limit. Design specifies concurrency where it is known to improve performance. Implementation may add only concurrency that changes nothing observable: the same results, the same failures under the design's precedence, the same number of calls and the same order.
- **Failure precedence across several effects** is stated once, as behaviour, wherever a use case has more than one effect that can fail.
- **Stack.** Selected, recorded and reviewed by `guideline:stack-selection`. Onboarding a product creates the first version of its system's technical design, holding the stack (`pattern:technical-design-parts` § Shape, part 25), before any use case is designed.
- **Packages.** A design binds a responsibility to a named package through a type parameter whose values the selected standard defines, or states a kind of package as a constraint the implementation satisfies under its library criteria.
- **Undecided means reported.** A difference that the design, its types and the standards did not decide is a gap to report, never an implementer's choice.
- **A closed inventory.** An implementation has exactly the functions the rules produce. Work no rule produces is raised: if it would add a function or change a result at a boundary, the implementer stops and raises it; otherwise it proceeds inline and reports it. The functions the rules produce include the composed units `guideline:function-layers` § One responsibility to test calls for; that rule is one the inventory is drawn from, not a licence for an implementer to add units.
- **The feedback path.** Every implementation session lists the choices no document decided, in the form of `pattern:undecided-choice-report`, each entry tagged with its home below. Reports are de-duplicated before anyone rules.

| Home | Who rules |
| --- | --- |
| This design, or a type definition | Design |
| An implementation standard | Implementation |
| A missing or ambiguous criterion | The use case's owner |
| A platform fact learned by running | Recorded in the knowledge base; Design reads it |
| A new type | Design, starting as an unregistered responsibility written in full |

A ruling reaches existing, tested code only when its design next changes, so the path itself causes no churn. A session loads only the types its design uses; a type no ratified design uses becomes a candidate to retire. Where reading cannot find a late need (in the content site's build, 21 of 47 were found only by running), Design asks for a probe before ratifying.

**A ratified design is approved for implementation.**

## What a technical design holds

A design of the system, built up from the use cases it designs, holds every part of `pattern:technical-design-parts`, each present or stated as not applicable with a reason (`guideline:design-checks`, C2). Parts are cited by number, as `pattern:technical-design-parts` § Shape, part 3.

## Test cases

The test specifications of part 12 (`pattern:technical-design-parts`):

1. **Cases are data in the design.** Each case is produced from case templates crossed with the acceptance criteria, and carries an id. Types bring the kinds of test; behaviours bring the cases. Case templates belong to each unit a type produces, not to the type as a whole.
2. **The template slots include**, where they apply: absent in each other state, for every region specific to one state; repeatable, for every retry or reload; superseded, for every asynchronous resource; carries each field, for every declared error; and on the bound accepted, beside just outside the bound.
3. **Each template states how many values a rule gets.** A rule with no single bound, such as a pattern or an "exists" rule, gets one case per class of violation, and the template lists the classes.
4. **A test's name derives from its case id.** The stack adapter spells it.
5. **The list's strength is checked by mutation before the design is ratified, not by coverage.** For each surviving mutant, the designer adds a case that traces to a template or criterion and reports the gap, or records the mutant as equivalent, or records it as behaviour the design does not state, to rule on.
6. **A test with no template slot or criterion behind it**, or one that pins behaviour the design does not state, is measured as fluff.
7. **A test an implementation finds the design does not state** comes back to Design as a gap where it fits the level at which Design specifies cases. A low-level test that falls below that level, and should exist whatever the design approach, may instead be held by a foundational implementation standard, and needs no case here.
8. **Blind authoring is an optional, recorded mode** that feeds test generation. When it is used, the cases are de-duplicated in Design before ratification: two cases are the same when they cover the same criterion and the same slot of the same case template, the literal values then chosen by rule; the same slot with different expected results is a contradiction, sent to the use case's owner; a case only the blind author wrote is added, and if it traces to no criterion or template, it prompts a new criterion or a new kind of template; the merged list is stored in the design.
9. **The form waits for a trial.** The case-data form, and the final set of template slots, are settled after the cases trial, which compares cases as data, with and without typed lines, case by case and with branch coverage.

## What a technical design is not

Code, infrastructure code included; a use case; a visual identity or master artwork; a run of a migration in production; a runbook for operating the system, or the operating of it.

## Working principle: typed steps

**Standing: a working principle, not a ratified standard.** It is adopted as the working principle for service-style function code, subject to the trials listed in `decision:2026-12-04-complete-typed-steps-expanded-by-design` § Rationale, under **When to revisit**. That Decision's approval mark records the adoption, nothing more. The principle directs the design-format work and the trials; it does not change what a ratified design must hold. Until a later Decision ratifies the design format, `pattern:technical-design-parts` § Shape, part 3, applies as ratified, with each responsibility carrying a language-neutral id (`guideline:interfaces-and-naming`).

### The principle

1. **A closed inventory.** An implementation has exactly the functions the rules produce; anything else is raised, never improvised. This part is ruled now, not only as a principle (§ Who decides).
2. **One typed line per step that carries behaviour.** Each effect, check, calculation and decision in a use case is one line, with its parameters and named results.
3. **Type definitions say what each type produces**, written once, with the layer of `registry:function-layers` each product sits at.
4. **Design expands the lines before ratification.** The expanded inventory is a generated view inside the design: never edited by hand, never recorded after an implementation passes. A design pins the versions of the type definitions it uses, and a check compares the inventory extracted from the code with the expansion.
5. **No hand-written atomic inventory.**

### Scope

Service-style function code. Presentation, pages, build-time content and infrastructure need a different unit of design; this principle says nothing about them.

### Untested

In every run the implementer did the expansion. Whether Design can expand mechanically, and get what sessions wrote, is for the trials.

### How it fits the composed-function rule

`guideline:function-layers` § One responsibility to test is one of the rules the expansion applies: a type's products include the composed units that rule calls for, such as one composed unit that validates a request by arranging its field validators. "Prefer many composed functions" is therefore settled when a type is defined, not by the implementer. A closed inventory and many composed functions agree: there may be many, and every one is produced by the rules. A responsibility the rules do not produce is a gap in a type definition, reported through the feedback path, not a function an implementer adds.
