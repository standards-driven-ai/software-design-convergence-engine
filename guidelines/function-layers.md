---
guideline_uuid: 7a4bee62-5750-435a-a4e8-7a6079d49acd
guideline_slug: function-layers
title: "Layered Functions"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: e963fbb9-7b40-4265-a7e5-bb5ee057f057, record_title: "Every design decomposes into atomic, composed and use-case functions behind a thin entry shell"}
  - {record_kind: decision, record_uuid: 47533aa4-9e48-4d40-b012-6436bb61fe68, record_title: "A design wraps a third-party package used in several places in one function of our own that states our intent"}
  - {record_kind: decision, record_uuid: 433ae0f9-8d3c-4734-96d8-887cace9b3e7, record_title: "Validation runs in its fixed order and reports every failure it can determine"}
---

# Layered Functions

How every design decomposes into atomic, composed and use-case functions behind a thin entry shell, how they may call one another, and where a third-party package is called. Read it before drawing a design's responsibility inventory or call graph. The layers themselves: `registry:function-layers`. Why: `decision:2026-11-27-layered-function-architecture` and `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function`.

## Layers

Every responsibility in a design, and every function that fulfils it, belongs to one layer of `registry:function-layers`: atomic (pure or effect), composed, or use-case; or it is the entry shell, which is not a layer.

**Dependencies form a directed acyclic graph.**

- use-case → composed, atomic;
- composed → composed, atomic, without cycles;
- atomic → domain constants and types. Packages, the standard library or third-party, are not limited by layer: no rule limits an atomic function to the standard library. Where a third-party package is called is § Third-party packages.
- Nothing calls upward, or sideways into another feature's use-case function; reuse across features happens at composed or atomic.

## Responsibilities anchor the inventory

Use cases map to the design through responsibilities, which the design must define (`pattern:technical-design-parts` § Shape, part 2), each drawn from the registry of responsibility types with its parameters (`backlog:define-responsibilities`). Cross-cutting responsibilities are designed once, in the factories' designs.

## One responsibility to test

1. **Single responsibility is the highest-priority reason for separating concerns.** Every responsibility in a design, and every function that fulfils it, has one responsibility to test.
2. **A use-case function only arranges** the functions that support its use case, reading as close to natural language as the language allows. Its test specification checks that it calls the right behaviour at the right time.
3. **Any work a use-case function would do itself is a responsibility** that moves into a composed or atomic responsibility, which is tested for it.
4. **Prefer many composed functions to a few that only extract shared code.** A composed responsibility owns each piece of work fulfilled by arranging other units, whether or not another use case uses it today.
5. **Size is an indication, never a rule.** This standard takes under 10 lines as its indication, for TypeScript and Python, that a function holds one responsibility; other languages may differ.

## Generic operations and named rules

1. **An atomic responsibility is one generic operation.** An effect atomic performs one generic operation of one class of interaction, reusable across record types: getting an item from a key-value table, writing an item to a table, calling one downstream service, publishing one event type. The use-case function names the specific table, the item type and the validated parameters, and wires them in. One operation is not one line of code. A calculation or transform is one generic operation (`subtract`), and a field validator applies one generic check to the value it is given (`validate-presence`, `validate-format` with the pattern and the failure as parameters); each call still checks one rule.
2. **There are no getters or setters.** A generic atomic that writes an item to a store is an operation; a setter on an object is not.
3. **Business checks and decisions are one named function per rule** (`validate-price-currency-matches`, `decide-is-affordable`).
4. **When a unit is generic: a working rule, to be tested in the trials.**
   - A step is **one named function per rule** when its correctness can be stated only by citing a business rule: a check whose failure, or a decision whose outcome, the acceptance criteria fix for this domain. Its name states the rule. In the validation order, the cross-field and business-rule steps are of this kind.
   - **Every other step is a generic operation**: an effect; a calculation or transform; a check applied the same way to every field (presence, type, format, membership in a vocabulary). Everything specific arrives as a parameter: the target, the operands, the pattern, the vocabulary, and the failure it raises, passed as data.
   - **The test, when in doubt:** would a reader, given the unit's name and the call that passes its arguments, need the acceptance criteria to know what is being enforced? If so, it is one named function per rule.
   - **A generic operation is never duplicated.** A named function whose rule needs a generic operation calls that generic function rather than copying its work. Since an atomic calls none of our other units, a named function that calls a generic one is composed.
   - A calculation built from several operations is a composed responsibility named for its result; its parts stay generic.
   - A case the working rule does not settle is an open question in the design (`pattern:technical-design-parts` § Shape, part 14).
5. **Cases the working rule settles.**
   - **Checking that a record named by another record exists is not a generic function of its own.** The generic unit is fetching a record (an effect atomic). A composed function fetches the first record, reads the referencing value from it, fetches the second record and returns whether it exists. No `check-exists` atomic is drawn.
   - **Mapping a value to a label is atomic, but not necessarily generic.** It is one pure operation with no composition; whether it is a generic lookup given the table, or one named function, follows the test above: if a reader needs the acceptance criteria to know which labels are right, it is named.
   - **Checking one field against a limit fixed by the acceptance criteria may use a generic comparison** that takes the value and the limit (`is-at-most(value, limit)`), with the limit a named constant taken from the criterion and passed by the composed validator. *Not yet binding:* this clause binds once its worked example (§ Examples, *A field against a limit*) is ratified with this guideline's Decision. Until then, a design that applies it records the choice as an open question (`pattern:technical-design-parts` § Shape, part 14).

## Examples

- *Validating input.* A use-case function does not validate its input itself. A composed responsibility owns validating that input (`validate-registration-input`) and arranges atomic validators, each pure and each checking one rule: a field's presence, its format against a pattern, a cross-field or business rule. Its test specification checks that it applies the right rules, in the fixed validation order, reporting every failure it can determine and skipping a rule that depends on one already failed (`guideline:data-contracts-and-validation` § Validation); each atomic validator's checks its one rule.
- *Batch-getting items.* A use-case function that batch-gets items from a key-value store, such as a DynamoDB table, still does not define how. A composed responsibility owns one batch-get request and is tested for that. It composes its own parts: formatting the request (possibly shared with other requests) and an effect atomic, the client that calls the SDK. It returns the items it got together with the keys the store left unprocessed, or a cursor to the next page. Unprocessed keys are a successful partial result, not a failure. Whether to fetch more, with what back-off, or to hand the cursor to a caller that wants one page now and another later, is the caller's choice: the use-case function declares the behaviour it wants.

- *A record named by another record exists.* An order names its customer by `customer_id`, and the criteria say an order may be placed only for an existing customer. The inventory holds one effect atomic, `get-item` (table, key), and one composed function, `customer-of-order-exists`, which calls `get-item` for the order, reads `customer_id` from it, calls `get-item` for the customer and returns whether one came back. There is no `check-customer-exists` atomic and no generic `check-exists` atomic: existence is the result of a fetch, and the composed function is tested for the arrangement.
- *A field against a limit* (the worked example the limit clause awaits). Acceptance criterion AC-3: "A display name is at most 64 characters." The inventory:

  | Id | Responsibility | Layer | Takes | Returns or raises |
  | --- | --- | --- | --- | --- |
  | `is-at-most` | Whether a number is at most a limit | atomic-pure | `value: number`, `limit: number` | `boolean` |
  | `measure-length` | The length of a text in characters | atomic-pure | `text: string` | `number` |
  | `DISPLAY_NAME_MAX_LENGTH` | The limit AC-3 fixes, `64` | domain constant | | |
  | `validate-display-name-length` | AC-3: a display name is at most `DISPLAY_NAME_MAX_LENGTH` characters | composed | `display_name: string` | nothing, or `DisplayNameTooLong` |

  `validate-display-name-length` calls `measure-length`, then `is-at-most` with the constant, and raises `DisplayNameTooLong` when it is false. The rule keeps its name at the composed layer, where its test specification cites AC-3 (63, 64 and 65 characters; an empty name is a presence check, not this rule), and the comparison stays one generic operation tested once. The rejected form is a dedicated atomic `is-display-name-within-limit(display_name)` holding both the length and the `64`: a second home for the comparison, and a limit hidden inside a function.

## Managers, failures and re-attempts

- **A use-case function declares the behaviour it wants**, and is the only layer where transaction, error and retry managers appear. The units it wraps stay free of managers.
- **A re-attempt after a transient failure**, under the configured retry policy, is appropriate. **A re-attempt after a non-transient failure is a bug.**
- **A composed function that cannot complete an operation raises its error to the use-case function**, which may handle it, including by recording it with the error manager.
- **Atomic and composed functions communicate only through what they return and the errors they raise.**
- **Ledgers.** A use-case function may record each successful and each failed transaction to a transactions ledger and, separately, each error to an errors ledger. An error can occur in a successful transaction as well as in a failed one. The transactions ledger, the errors ledger and the error manager are named here as roles only; their own standard is still to come.

## Purity

Pure atomics take arguments and return values, perform no I/O and raise nothing for domain rules; validation happens upstream. Serialization happens only in a response-shaping unit.

## Errors

Atomics raise typed errors from one shared error vocabulary; composed units propagate them, never translating or swallowing; translation to client-facing codes happens at the entry shell or a declared translation unit.

**Entry shells** import only a use-case function's public surface: a factory call and the invocation.

## Language variance

The design fixes responsibilities, layers and edges, each function's language-neutral id, and what each takes and returns (`guideline:interfaces-and-naming`); spelling and parameter order are the stack adapter's, since they shift by language. Where a language's idioms force a different set of functions, the implementer records the divergence; it may never add behaviour, weaken a guarantee or change a contract. Three names keep the per-language parts apart, and standards never use the bare word "adapter":

- **adaptation:** Design's record of how a design shifts on one option, such as one language;
- **stack adapter** (or language adapter): the per-option package an engine works through; in speech, "the Rust adapter". Ownership inside it stays split: Design writes its adaptations, the implementation side writes its rules and code; the adapter is where both are found, not a new owner;
- **provider adapter:** code for one provider behind a port.

Responsibilities plus an adaptation and a stack adapter per language let one language be swapped for another that has them.

## Test coverage follows the layers

Atomic aims for full line and branch coverage, with 80% or more acceptable when the untested paths add little; composed proves orchestration, pass-through, short-circuiting and that parameters change results; use-case covers every happy path and documented error case, and checks that it calls the right behaviour at the right time. Every unit has positive and negative tests.

## Third-party packages

1. **No rule limits an atomic function to the standard library.** Packages, the standard library or third-party, are not limited by layer. An atomic function still depends on none of our other units.
2. **A third-party package used once may be called directly** by the function that needs it.
3. **Once a package is used in several places, the design wraps it in one function of our own** whose id, name and parameters state our intent, not the package's, so a switch or a change to the package touches that one function. The functions that would have used the package depend on the wrapper instead. Read from that purpose, a package is wrapped once a switch or change to it would otherwise touch more than one function of the design.
4. **The wrapper is a responsibility of its own, at the atomic or composed layer** of `registry:function-layers`. It is atomic when it is one operation: effect when the package performs I/O, pure otherwise. It is composed when stating our intent takes arranging several units; a package's I/O stays in an effect atomic, since a composed function does no I/O of its own. A function that depends on a wrapper atomic is composed or use-case.
5. **No wrapping for its own sake, and no replicating a package.** A wrapper that only renames the package's call states no intent of ours; one that re-implements what the package does duplicates it.
6. **A vendor's service stays behind its provider adapter** (§ Language variance), whatever the number of uses: that serves vendor independence (`guideline:design-principles` § Vendor independence), a different intent, and is unchanged.
