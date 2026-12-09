---
decision_uuid: 85479847-c702-4872-a8d2-634cf8d8669a
decision_slug: 2026-11-27-what-design-produces
title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [documentation]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph

## Challenge Statement

This engine produces one result kind, technical-design, and nothing yet says what one holds or how precise it must be. The shared technical-design definition, `0.1.0`, is a separate item in the standards repository and does not exist yet. Without this standard, two sessions given the same use case would hand implementers designs of different depth, and implementers would fill the gaps differently: the divergence this engine exists to remove. Two further gaps showed in the second comparison trial of design detail (2026-12-02). Nothing named an owner for whether a caller waits, for concurrency, for background work or for ordering between asynchronous parties: the content site's only production defect was an unstated ordering, and every implementation session, at every level of design detail, listed 13 to 21 choices no document decided. And test names agreed at only 0.04 to 0.28 in every arrangement, because nothing said how test cases are produced, identified or named.

Sources for the parts established practice puts in a design, read 2026-12-07: the arc42 template's twelve sections (https://arc42.org/overview: context and scope, quality requirements, deployment view, crosscutting concepts, architectural decisions, risks and technical debt, glossary); Malte Ubl's account of design docs at Google (https://www.industrialempathy.com/posts/design-docs-at-google/: context and scope, alternatives considered, and the cross-cutting concerns security, privacy and observability); Google's Site Reliability Engineering book, chapter "The Evolving SRE Engagement Model" (https://sre.google/sre-book/evolving-sre-engagement-model/: a production readiness review covers interservice dependencies; instrumentation, metrics and monitoring; capacity planning; change management; and performance as availability, latency and efficiency); Microsoft's Threat Modeling Tool documentation (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats: the STRIDE threat categories, used to find security issues during design); and the Rust RFC template (https://github.com/rust-lang/rfcs/blob/master/0000-template.md: drawbacks, rationale and alternatives, unresolved questions). "Design" here means technical system design, user experience and interface included; migration plans are a design result (`decision:2026-11-27-design-boundary`).

## Decision

A technical design describes the system as a whole, and is finished when independent implementers given only it and the standards it cites would fulfil the same responsibilities, at the same layers, with the same call graph, and pass the same test cases. The design decides and implementation fulfils, with a table of who decides each class of choice, a closed inventory and a feedback path for what no document decided. A design holds twenty-four numbered parts, and its test cases are data built from case templates crossed with the acceptance criteria, checked by mutation. What a design holds, who decides, and how its test cases are specified: `guideline:technical-design`.

## Rationale

A design exists so that independent implementations converge: the same responsibilities, the same decomposition, the same behaviour and results. The layered architecture states that purpose, and the precision test applies it to the whole result: if implementers can diverge, the design has left a decision to them. The design makes the decisions and implementation fulfils them, so whatever would change behaviour across implementations belongs in the design, and whatever only changes how one language expresses it does not.

That balance is the core trade-off. A design that fixes the decomposition is longer and takes more design time per use case, but a higher-level design of components and contracts leaves the decomposition to each implementer, and two implementations diverge. At the other extreme, a design that names every function and parameter becomes a pseudo coding language, specified to the point where the code might as well be written and tested in the design. The design therefore states responsibilities, their types and parameters, layers, edges, ids and test cases, but not how a function is spelled or the order of its parameters, which shift with the language implemented. The signal of a wrong balance is implementation regularly reporting the design incorrect: gaps or overspecification, especially when one language always turns out flawless and another always has gaps.

Everything that changes what a client sees or how the system behaves has the design as its owner, and everything left undecided must surface rather than be filled differently by each implementer; the table of owners assigns each class of decision on that basis. Timing is the clearest case: whether a service gets data from another service in a synchronous or an asynchronous call, and whether a long-running task runs in the background, both change behaviour a client sees, and every executed declarative system the research read decides them in the design. Concurrency that can be observed is the same kind of decision, so it is the design's; concurrency that changes nothing observable is technique, and leaving it to implementation means implementation is not handicapped when an experiment shows a better alternative, since performance backed by evidence beats performance backed by supposition. Failure precedence is stated because it decided which failure a client saw in the trial. Keeping unproduced work inline and reporting it, as the trial did, let sessions agree while four gaps in the type registry stood; stopping for anything that adds a function or changes a boundary result closes that, and tagging every report with its home lets the right owner rule without churning existing code.

Test cases as data, each with an id, are the only mechanism proposed that gives the same test cases every time; deriving test names from case ids removes the one point where every arrangement in the trial diverged. The third pass found where cases were lost: templates on a type rather than on each unit it produces left units untested, and the losses clustered in the slots now listed. A coverage figure shows what ran, not what the tests would notice, so the list's strength is checked by mutation, and a surviving mutant becomes a case, an equivalence or a stated gap rather than a silent pass. A test the design does not state is either a gap at the design's level, which belongs in the design so every implementation gets it, or a low-level test every implementation should have whatever the design, which a foundational standard can hold once.

A design describes the system as a whole rather than a change from one state to another, and each use case designed builds into it. Working out the change from the current state is the implementer's, with the overall design available, so the design stays one coherent description instead of a series of deltas to replay. Listing what a design holds turns "precise enough" into something a reviewer can check part by part (`decision:2026-11-27-design-checks`). Test specifications belong to the design because use cases say why something is tested and responsibilities give a consistent how (`backlog:carry-forward-proven-engineering-practices`). The migration plan is a design result, which lets a design be staged behind it while the irreversible run stays outside this engine.

Parts 15 to 24 come from what established practice puts in a design and the first fourteen lacked. Each is a decision that, left out, two implementers would make differently: what crosses the system's boundary, which limits and resources meet a quality target, what happens when a dependency fails, which threats are answered and how, what is logged and alerted, how a change is released and undone, why a significant choice was made, and what each domain term means. The arc42 template, design docs as practised at Google, Google's production readiness review and threat modelling with STRIDE agree on these parts, though each names them differently; they are fitted here to what Design already holds. Goals are the use cases' and non-goals the deferred scope's, so neither is a new part. Emergency response and runbooks are left out, because operating the system is not Design's (`decision:2026-11-27-design-boundary`). The new parts are written as decisions a reader can check, not as prose sections, so C2 can confirm each is present or stated as not applicable, and C11's readers have the same context, failure and security decisions to derive from. Adopting a whole template such as arc42 would bring parts this engine already holds under other names, and parts, such as a building-block view, that the responsibility inventory replaces; adding only the missing parts keeps one home for each.

**When to revisit:** when unobservable technique proves observable in practice (then the line between the two owners moves); when the feedback path's reports outnumber the results they concern; when a concurrent group's join needs a unit of its own; after the cases trial, or when narrowing cases is found to drop behavioural coverage; when the shared technical-design definition is written (this list becomes its parts, or defers to them); when independent implementers given one ratified design diverge in a way this list did not cover; when implementation regularly reports a design incorrect, or one language always fits a design and another always finds gaps. When a design must hold something none of the twenty-four parts covers.

## Options Considered

### A design of the whole system that fixes responsibilities, layers and call graph (chosen)

**Advantages**

- Checkable: two readers can derive the responsibility inventory and compare.
- Implementations converge on decomposition, behaviour and results, which is the purpose of a design.
- Leaves implementers only the choices that shift with a language, such as spelling, parameter order and idioms, and technique that cannot be observed.
- Every class of decision has one owner, and gaps surface as tagged reports that reach the owner who can fix them.
- One id per case lets two implementations be compared case by case.
- One coherent description of the system, built up use case by use case, with implementation deriving each change from it.
- Holds each part established practice puts in a design (context, quality targets, capacity, dependency failures, security and privacy, observability, rollout, design choices, risks, glossary), each with one home beside the parts Design already holds.

**Disadvantages**

- Longer designs, and more design time per use case.
- The balance between precision and overspecification must be watched; it shows only when implementations report gaps or overspecification.
- Twenty-four parts take longer to write and review, even where several are stated as not applicable.
- Designs state more: precedence, joins, bounds, time limits and case data; more stops while type definitions are incomplete.
- The case-data form and the final template slots wait for a trial.

### Timing, concurrency and ordering left to implementation

**Advantages**

- Shorter designs.

**Disadvantages**

- Ordering, the class of the one production defect, has no owner.
- Each implementer decides behaviour a client sees, so implementations diverge.

### Every performance choice in the design

**Advantages**

- Nothing left to the implementer.

**Disadvantages**

- Supposition fixed in the design; implementation cannot adopt a better alternative that experiment shows.

### Cases written as prose per design, with coverage as the measure

**Advantages**

- No case templates to keep up; coverage is a single figure.

**Disadvantages**

- Names and cases diverge, as every arrangement in the trial showed for names.
- Coverage shows what ran, not what the tests would notice.

### A higher-level design (components and contracts only)

**Advantages**

- Faster to write and shorter to read.

**Disadvantages**

- Implementers choose the decomposition, so two implementations diverge; fails the convergence purpose.
- Behaviour the design did not decide is decided differently by each implementer.

### A design that names every function and parameter

**Advantages**

- Nothing about the inventory is left to derive.

**Disadvantages**

- Becomes a pseudo coding language, specified to the point where the code might as well be written in the design.
- Names and parameters shift by language, so the design would favour one language and leave gaps in another.

### A design as a record of one change, from one state to another

**Advantages**

- Each design is small and says exactly what to change.

**Disadvantages**

- The system's design is scattered across a series of change records that must be replayed to know the whole.
- Implementers cannot check a change against an overall design, because none exists.

### The first fourteen parts only

**Advantages**

- Shorter designs, and nothing more to check.

**Disadvantages**

- Context, quality targets, capacity, dependency failures, security, observability, rollout, design choices, risks and terms are left to each implementer, who would decide them differently.
- C2 cannot report a missing threat analysis or failure behaviour, because no part asks for one.

### A whole established template, such as arc42

**Advantages**

- A known, documented structure that many readers recognise.

**Disadvantages**

- Its views overlap parts Design already holds under other names, so the same decision would have two homes.
- Its building-block view describes structure the responsibility inventory already fixes more precisely.
- Its sections are prose, so completeness is harder to check part by part.

## Consequences

- `engine.yaml` lists technical-design in `produced_result_kinds` only when this standard is signed.
- The shared technical-design definition, when written, should take these parts as its starting point; until it exists, this list is the working definition.
- C2 (completeness, `decision:2026-11-27-design-checks`) checks parts 15 to 24 as it checks the rest: each present, or stated as not applicable with a reason.
- Part 19 asks a design to answer threats; how a responsibility that answers a threat is typed and traced, as C3 traces criteria, stays with `backlog:security-responsibilities-from-threats`.
- Type definitions, when written, carry case templates per unit they produce (`backlog:define-responsibilities`); check C3 (`decision:2026-11-27-design-checks`) can trace each case id to its criterion.
- A trial example marks a group `concurrent(join: all-complete-then-precedence)`; that syntax is proposed and untested, and waits for the design format (`backlog:define-responsibilities`).
- The knowledge base that holds platform facts learned by running is not yet defined in this engine.
- How a design versions itself and what change is breaking are `backlog:design-versioning-and-breaking-changes`; which presentation formats are required is `backlog:design-presentation-formats`.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
