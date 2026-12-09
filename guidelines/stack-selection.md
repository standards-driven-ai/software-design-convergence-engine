---
guideline_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b
guideline_slug: stack-selection
title: "Stack Selection"
record_schema_version: 1
standing: draft
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
---

# Stack Selection

How a product's stack is selected, how a stack in hand is judged against a product, what a selection leaves in the technical design, and how a stack is reviewed later. Read it before choosing or changing any layer of a product's stack, before onboarding a product to this engine, and whenever a stack change is proposed. Why: `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`.

## Which Method Applies

1. **A group selects its stack-selection method when it initializes this engine**, as the standard that fills this engine's slot `stack-selection-method` (`engine.yaml`, `standards_slots`). The group's selection governs every product in its workspace, and a project's own selection governs that project.
2. **This guideline is the method wherever no other is selected.** A selected method replaces it whole; nothing below is mixed with another method.

## One Function, Used Two Ways

- **Recommending** takes the inputs (§ Inputs) and produces a choice for each layer, each with the rule that produced it.
- **Judging fit** takes the same inputs and a stack in hand and marks each layer as one of: *fits*; *misfit* (it fails a requirement, a target, the posture or the run-cost ceiling); or *departure* (it differs from what the layer's standard selects and breaks nothing).

The same steps serve a new product, a product that already has a stack, and a stack review.

## Inputs

Each input is read where `pattern:stack-selection-inputs` says it is recorded, and only what cannot be read there is asked, as a closed question by that pattern. A missing input is put to the member, never assumed.

## The Layered Evaluation

The evaluation is `pattern:layered-stack-evaluation`: the layers of `registry:stack-layers` in order, filters, then the layer standard's order of preference, then the budget, posture and pairing tests across layers. What it rests on:

- **The weighing is the layer standard's, not the session's.** A session applies the layer standard's closed questions, conditions, default and order of preference; it does not weigh the options again for one product.
- **A standing choice of the group yields only by the layer standard's margin:** only where that standard says another option costs materially less, by the margin it states.
- **No option passing is an outcome,** put to the member with the cheapest relaxation that would let an option pass.

## Cost

1. **Never select a paid option over a free one** unless the paid option offers value that is meaningful to the group and worth its cost from the group's perspective. That value, and why it is worth the cost to the group, is recorded with the layer's choice at selection. A paid option chosen because a standard names it, with no such value recorded, is a misfit.
2. **Every figure used to compare options is cited** to the provider's own pricing page with the date read, or marked unverified (the kernel's `guideline:sourcing-and-citation` § Unknowns Are Marked, Never Filled).

## The Review at Selection

Before a stack is put to the member, an agent that did not make the selection checks each layer `registry:stack-layers` marks hard to reverse against the inputs, not the layer standard, so the check does not share that standard's blind spots: `pattern:stack-review-at-selection`.

## Putting It to the Member

1. **The recommendation is one line per layer and one question** (`pattern:stack-recommendation`): apply it, or walk through it.
2. **A preference reaches as far as its holder decides.** For one product: a Constraint in its use cases, with its reason. For the group: a standing choice, or the group's own selection or override of a layer's standard. For everyone: a change to the layer's standard, by a Decision.
3. **A choice against the recommendation is a departure.** The design records the recommendation, the choice, and the consequence the layer's standard predicts, under risks and accepted debt (part 23).
4. **A recommendation is applied without the walk-through offer only once its layer's standard has passed its bar:** blind runs on a case bank that includes boundary cases whose answers were written by someone other than the standard's author, and the first three real products through the review at selection with no poor selection. Until then the member is always asked the question in rule 1.

## The Record a Selection Leaves

The stack is part of the system's technical design, ratified with it: what each layer's record holds is `pattern:technical-design-parts` § Shape, part 25. What the stack puts in force (the standards a project selects and locks) follows from it.

## Onboarding a Product

A product's stack is settled, and the first version of its system's technical design written to hold it, before any of its use cases is designed: `pattern:onboarding-a-product-stack`, in its form for a new product or for one that already has a stack.

## The Stack Review

A review is run by `pattern:stack-review`; the events below open one, and the cause table says what each cause teaches.

### What opens one

- A proposal to change a layer's technology. A change of tier or size within one technology is not a stack change.
- A recorded assumption crossed, read from the design's own observability and from the bill on a schedule.
- A change to any input.
- A change by the technology's owner to its price, terms or lifetime.
- A design change that adds a service to make up for a chosen one.
- The release of a changed layer standard, which re-runs the fit judgement on every live product's recorded inputs.

### What it answers

The review asks first whether the member departed from a recorded recommendation, then names the causes, one or more, each by this table, with the home of its lesson:

| Cause | Was the selection poor? | Home of the lesson |
| --- | --- | --- |
| The member's recorded departure | No | None; the predicted consequence is checked |
| Inputs changed, or a stated load or target was outgrown | No | None |
| The owner changed price, terms or lifetime | No | The facts recorded about that option |
| A need existed and was not in the written inputs | No, unless `pattern:stack-selection-inputs` should have drawn it out | Taking in the product's needs |
| A written input was wrong at the time | No | Whoever stated it |
| A fit technology was designed or built on poorly | No | The design or implementation standard |
| The layer standard's rule chose a sub-optimal option from correct inputs, or rested on a wrong fact or estimate | Yes | The layer's standard, or the facts about the option |
| The selection did not follow the standard, or ignored a written input | Yes | The selecting session's conduct and the review at selection, not the standard |
| None of these | No | None; no change is warranted |

Whether the stack should change is answered separately: a poor selection can be right to keep, and a sound one right to change.

**A poor selection** is one where, given the inputs written down at selection time, the choice was sub-optimal. A stack change with requirements, posture, targets, run-cost ceiling, load and the owner's terms all unchanged, and no recorded departure, always opens a review; the selection was poor only when the review finds a cause marked "Yes".

### What a poor selection leaves

Each poor selection leaves a backlog item in the home of its lesson and a case in the layer standard's case bank (`pattern:stack-review`, step 3). A changed layer standard passes its whole case bank in blind runs before release; its measure is the bank's pass rate.
