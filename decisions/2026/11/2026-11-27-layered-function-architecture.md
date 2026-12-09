---
decision_uuid: e963fbb9-7b40-4265-a7e5-bb5ee057f057
decision_slug: 2026-11-27-layered-function-architecture
title: "Every design decomposes into atomic, composed and use-case functions behind a thin entry shell"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [repository-structure]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Every design decomposes into atomic, composed and use-case functions behind a thin entry shell

## Challenge Statement

The precision test (`decision:2026-11-27-what-design-produces`) needs one decomposition that every design uses, so two designers produce the same responsibility inventory and two implementers the same call graph. Established layered-function practice supplies that decomposition. A layer per responsibility is not enough on its own. Two designers also need the same answer to four further questions: when a piece of work is split out of a use-case function into a responsibility of its own; when an atomic responsibility is one generic operation and when it is one function per rule; how failures and re-attempts pass between the layers; and what to call the per-language parts a design is carried through. The second comparison trial of design detail (2026-12-02) found that nothing said when a unit is generic, so two designers drew the line differently.

## Decision

Every responsibility in a design, and every function that fulfils it, belongs to one layer of `registry:function-layers` (atomic pure or effect, composed, use-case) or is the thin entry shell. Dependencies form a directed acyclic graph; each unit has one responsibility to test; a use-case function only arranges, and is the only layer where managers appear; atomics are generic operations and business rules are one named function each; the design fixes what is language-neutral and the stack adapter what shifts by language; and test coverage follows the layers. The rules, with the working rule for when a unit is generic and the examples: `guideline:function-layers`.

## Rationale

A design is meant to let independent implementers produce the same function inventory and call graph, and that needs one decomposition every design uses. Single responsibility holds for every kind of function: an atomic function does one thing, a composed function arranges others into a reusable capability, and a use-case function expresses one case meaningful to a user, reading in the direction of natural language. A fixed layer per function, a fixed edge set and defined responsibilities make the inventory derivable, so two designers given the same use case reach the same functions and edges.

A use-case function that only arranges is tested for one thing, that it calls the right behaviour at the right time; one that also does work must have every such responsibility tested there too, which makes its testing needlessly complex. Extracting a composed function only when a second use-case function needs the same sequence would give smaller inventories, but it under-splits: under-split functions strain testing, let tests miss behaviour and leave more room for bugs. It also makes every new or changed use case depend on a search of the others ("is this used elsewhere?"), and that search fails across parallel branches, each of which can introduce the same functionality unnoticed. A rule that depends only on the responsibilities of the use case in hand gives two designers the same inventory. The price is larger inventories and more names, which the design's ids keep consistent.

An atomic function is one operation, and an operation is generic: getting an item from a table is one operation whatever the item and the table. One function per record type and table would multiply functions that differ only in their arguments, so the atomic exposes a generic request and the use-case function names the table, the item type and the validated parameters: two reads are two calls to one function. Field validators follow the same reasoning, since presence, type, format and vocabulary checks apply the same way to every field. Business checks and decisions differ: their correctness can be stated only by citing a rule of the domain, so the rule is the concept and deserves a name and its own tests, while a generic `check-equal` would wrap one operator and lose the rule's name from the design. A generic operation copied into a named function would be a second home for the same intent, so a named function calls the generic one instead; that keeps one place to test and to change it. The trial supports the direction without settling the line: sessions with generic atomics converged on the inventory with fewer functions (nine against twelve, all at full agreement), but the specifics moved into the use-case function and constants, where agreement was lower (0.47 against 0.89 on constants). The rule for when a unit is generic is therefore a working rule, tested in the trials, not yet a settled one.

Three cases the trials left open are settled by the same reasoning. Checking that a record named by another record exists is not an operation of its own: the operation is fetching a record, and existence is what a fetch returns, so a composed function fetches the first record, reads the reference, fetches the second and returns whether it exists; a `check-exists` atomic would be a second home for the fetch. Mapping a value to a label is one pure operation, so it is atomic, but whether it is generic depends on whether a reader needs the criteria to know the right labels, which the test already answers. A field checked against a limit the criteria fix is a comparison whose only specific is the limit, so a generic comparison given the value and the limit, called by a composed validator that keeps the rule's name, keeps one home for the comparison and puts the limit in a named constant. That last case changes what a design draws for many criteria, so it binds only once its worked example (`guideline:function-layers` § Examples) is ratified.

Batch-getting shows where a capability ends and a use case's policy begins. A composed function that kept requesting unprocessed items under back-off would assume every caller wants every item, which is not so: a caller is often a client that wants one page and needs the cursor to ask for the next one later. Returning what it got and what is left lets each caller choose. Failures follow the same line. Confining managers to the use-case layer keeps every other unit trivially testable, since nothing below carries a policy of its own; atomic and composed functions that communicate only through returns and raised errors can be tested by their inputs and outputs alone, and the use-case function, which declares the behaviour it wants, is where a failure is handled and recorded. A transient failure can succeed on a second attempt, so a re-attempt under a configured policy serves the use case; a non-transient one will fail the same way again, so re-attempting it wastes calls and delays the error, which makes it a bug. Recording transactions and errors in two ledgers keeps both visible: an error can occur in a transaction that still succeeds, which a single success-or-failure record would hide.

Fixing errors to one vocabulary, propagated unchanged and translated only at the edge, means a failure reads the same wherever it surfaces. The design fixes responsibilities, layers, edges and ids but not spelling or parameter order, which shift by language; one word per meaning (adaptation, stack adapter, provider adapter) lets a design cite each per-language part precisely, where "realization" named neither the record Design keeps nor the package an engine works through, and "adapter" already meant code for one provider behind a port. The top layer is named for the result it serves, the use case, rather than for "business", which says nothing about the layer's role.

Leaving the decomposition to each design would suit small features, which carry the full layering here, but two designs of the same use case would then differ, which fails the precision test. Small features pay a little structure for the same predictability every design gets.

**When to revisit:** when a ratified design cannot be expressed in these layers without a workaround; when responsibilities are defined (`backlog:define-responsibilities`); when two readers given one design split a use case differently (check C11); when a language's idioms make many small composed functions harmful (then recorded as a language divergence); when a trial tests the generic-unit working rule, or untyped records or scattered constants recur under generic atomics; when the standard for the managers and ledgers is written; when the shared layered-function standard is published and these rules move into it (`backlog:shared-layered-function-and-testing-standards`).

## Options Considered

### Fixed layers, with "use-case function"; one responsibility per function; generic atomics with named business rules (chosen)

**Advantages**

- Proven in earlier layered-function work; one decomposition to check every design against.
- Each function's test specification checks one responsibility; a use-case function's checks only the arrangement.
- Existence is read from the generic fetch and a limit is passed to a generic comparison, so neither the fetch nor the comparison gains a second home.
- Whether to split out a responsibility depends only on the use case in hand, so two designers reach the same inventory, and parallel branches cannot each hide the same work inside a use-case function.
- An atomic is one operation, reusable across records and fields; each business rule keeps a name and its own tests; a generic operation has one home.
- Every unit below the use-case layer is free of managers and policy, and communicates only by returns and errors, so it is trivially testable.
- Responsibilities and layers are language-neutral, so one design serves several languages.

**Disadvantages**

- Small features carry the full layering, and inventories are larger, with more ids to build.
- Specifics move to the use-case function and constants, where the trial's agreement was lower.
- The generic-unit rule is a working rule until the trials test it, and its limit clause binds only once its worked example is ratified.
- A record-existence check is a composed function, one more inventory row than a single `check-exists` call.

### Leave decomposition to each design

**Advantages**

- Less structure for small features.

**Disadvantages**

- Two designs of the same use case differ; fails the precision test.
- Managers and policy can sit anywhere, so units are harder to test in isolation.

### A composed function only when two or more use-case functions need the same sequence

**Advantages**

- Smaller inventories; a sequence is extracted only once a second use exists.

**Disadvantages**

- Use-case functions hold work of their own, so their test specifications must cover every such responsibility.
- Under-splits, which strains testing, lets tests miss behaviour and leaves more room for bugs.
- Every new or changed use case needs an "is this used elsewhere?" search, and parallel branches can each add the same functionality unnoticed.

### A batch-get composed function that continues with unprocessed items under back-off

**Advantages**

- A caller that wants every item gets them from one call.

**Disadvantages**

- Assumes every caller wants every item; a client that wants one page and the cursor to the next is forced to wait for all of them.
- Fixes one policy in a capability that callers with different needs could share.

### One function per record and per field rule

**Advantages**

- Agreement on constants was higher in the trial; every function names its record or field.

**Disadvantages**

- Overly specific for an atomic function: functions multiply that differ only in their arguments.
- More functions, and more test specifications, for the same behaviour.

### Generic everything, business checks included

**Advantages**

- The fewest functions.

**Disadvantages**

- A generic `check-equal` wraps one operator and adds no concept.
- The business rule loses its name, so a reader needs the acceptance criteria to know what a call enforces.

### Keep "realization" for the per-language part

**Advantages**

- No new terms.

**Disadvantages**

- Names neither Design's per-option record nor the package an engine works through, so neither can be cited precisely.

## Consequences

- The layer vocabulary has one home, `registry:function-layers`; this Decision holds the rules over it.
- Check C4 (`decision:2026-11-27-design-checks`) reads layers under these rules; check C11 tests that two readers split the same use case the same way.
- A batch-get or paging responsibility returns what it got and what is left; the caller chooses what to do with the rest.
- Function layers are a selectable standards package that a design selects. The implementation side needs the same standard, so it is to be shared once the standards repository's layout is ruled (`backlog:shared-layered-function-and-testing-standards`).
- **Settled in the generic-unit working rule** (`guideline:function-layers` § Generic operations and named rules, item 5): a record-existence check is a composed function over the generic fetch; a value-to-label mapping is atomic but not necessarily generic; a field against a criteria-fixed limit may use a generic comparison given the value and the limit, binding once its worked example is ratified.
- **Open in the generic-unit working rule**, for the trials: whether a decision that a typed slug names a loaded item is a named function or a generic operation.
- "Realized" in `decision:2026-11-27-design-boundary` and `pattern:technical-design-parts` § Shape, part 9 (how a supplied visual identity is realized in software) is a different sense and is unchanged.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
