---
guideline_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b
guideline_slug: stack-selection
title: "Stack Selection"
record_schema_version: 1
standing: active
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

Each input is asked as a closed question. A missing input is put to the member, never assumed.

| Input | Form | Where it is read |
| --- | --- | --- |
| Requirements | Use cases, with their quality criteria and Constraints | The use cases taken in (`guideline:boundaries-and-intake`) |
| Posture | The product's posture value | The product's posture, as Software Product records it |
| Targets | Scenarios with numbers: at a stated load, a measure and its target; for an experiment, its success measure | The product's targets, recorded by Software Product beside its posture |
| Run-cost ceiling | An amount a month at each stated load, idle included | As for targets |
| Load | Now and at the growth target; idle, spiky or steady | As for targets |
| Time to first version | Weeks | As for targets |
| Compliance and data location | Stated rules | Use-case Constraints; the design's security part (`pattern:technical-design-parts` § Shape, part 19) |
| Who builds and runs it | Roles and what each knows; never named people | The group's standing choices |
| The group's standing choices | Provider, shared services, existing systems and data, tolerance for a vendor ending a product | The workspace Decisions that record them, each with its own review triggers |

Where the product's targets are not yet recorded, the session asks for them at selection and records them in the design's quality targets and capacity and cost (parts 16 and 17), stating that they were asked.

## The Layered Evaluation

1. **Layers are `registry:stack-layers`.** A layer is a slot of this engine's selection; a stack bundle is a filled set of layers. "None" is an answer for any layer. A need that no layer covers is raised on the feedback path (`guideline:technical-design` § Who decides), never fitted into another layer.
2. **Layers are taken in the registry's order**, the group's standing choices first, since provider and client platform constrain what follows.
3. **Per layer, filters then an order of preference.** Requirements, targets and the run-cost ceiling exclude options. Among what is left, the layer's standard gives the order of preference for each posture. A standing choice of the group yields only where the layer's standard says another option costs materially less, by the margin that standard states. When nothing passes the filters, that is an outcome: it is put to the member with the cheapest relaxation that would let an option pass.
4. **The weighing is the layer standard's, not the session's.** A session applies the layer standard's closed questions, conditions, default and order of preference; it does not weigh the options again for one product.
5. **Where no layer standard decides,** the session chooses, records the choice under the design's design choices (part 22) with the alternatives weighed, and reports the gap on the feedback path.

## Cost

1. **Never select a paid option over a free one** unless the paid option offers value that is meaningful to the group and worth its cost from the group's perspective. That value, and why it is worth the cost to the group, is recorded with the layer's choice at selection. A paid option chosen because a standard names it, with no such value recorded, is a misfit.
2. **Every figure used to compare options is cited** to the provider's own pricing page with the date read, or marked unverified (the kernel's `guideline:sourcing-and-citation` § Unknowns Are Marked, Never Filled).

## Three Tests Across Layers

1. **Budget:** the sum of every layer's cost at each stated load, and the sum of fixed minimums when idle, each within the run-cost ceiling.
2. **Posture:** every choice is allowed by the product's posture.
3. **Pairing:** each choice is costed together with what it forces in another layer: a store that cannot answer a required query forces a search layer, and that layer's cost counts against the store.

## The Review at Selection

Before a stack is put to the member, an agent that did not make the selection reads the inputs and the proposed stack and answers, for each layer `registry:stack-layers` marks hard to reverse: can this layer meet each target, the run-cost ceiling when idle and at the growth load, and each written constraint? Each "no" is a misfit, returned to the selection. The review reads the inputs, not the layer standard, so it does not share that standard's blind spots. Other layers take the standard's answer without this review.

## Putting It to the Member

1. **The recommendation is one line per layer:** the choice and the rule that produced it. The member is asked one question: apply it, or walk through it. Nothing tries to detect the member's experience.
2. **A preference reaches as far as its holder decides.** For one product: a Constraint in its use cases, with its reason. For the group: a standing choice, or the group's own selection or override of a layer's standard. For everyone: a change to the layer's standard, by a Decision.
3. **A choice against the recommendation is a departure.** The design records the recommendation, the choice, and the consequence the layer's standard predicts, under risks and accepted debt (part 23).
4. **A recommendation is applied without the walk-through offer only once its layer's standard has passed its bar:** blind runs on a case bank that includes boundary cases whose answers were written by someone other than the standard's author, and the first three real products through the review at selection with no poor selection. Until then the member is always asked the question in rule 1.

## The Record a Selection Leaves

The stack is part of the system's technical design (`pattern:technical-design-parts` § Shape, part 25), ratified with it. For each layer it holds the choice, the inputs it rested on, the rule that produced it, the assumptions that must stay true (as numbers where the inputs give numbers), any value that justified a paid option, the outcome of the review at selection, and any departure with its predicted consequence. What the stack puts in force (the standards a project selects and locks) follows from it.

## Onboarding a Product

- **A new product:** inputs complete, selection, the review at selection, the member's question, then the first version of the system's technical design holding the stack, before any use case is designed.
- **A product that already has a stack:** judge fit as if it were new. Each difference is recorded as a departure with its reason and predicted consequence, or as debt with a defined target and a trigger.

## The Stack Review

### What opens one

- A proposal to change a layer's technology. A change of tier or size within one technology is not a stack change.
- A recorded assumption crossed, read from the design's own observability and from the bill on a schedule.
- A change to any input.
- A change by the technology's owner to its price, terms or lifetime.
- A design change that adds a service to make up for a chosen one.
- The release of a changed layer standard, which re-runs the fit judgement on every live product's recorded inputs.

### What it answers

1. **Whether the member departed from a recorded recommendation**, asked first.
2. **The causes**, one or more, each with the home of its lesson:

| Cause | Was the selection poor? | Home of the lesson |
| --- | --- | --- |
| The member's recorded departure | No | None; the predicted consequence is checked |
| Inputs changed, or a stated load or target was outgrown | No | None |
| The owner changed price, terms or lifetime | No | The facts recorded about that option |
| A need existed and was not in the written inputs | No, unless this guideline's own questions should have drawn it out | Taking in the product's needs |
| A written input was wrong at the time | No | Whoever stated it |
| A fit technology was designed or built on poorly | No | The design or implementation standard |
| The layer standard's rule chose a sub-optimal option from correct inputs, or rested on a wrong fact or estimate | Yes | The layer's standard, or the facts about the option |
| The selection did not follow the standard, or ignored a written input | Yes | The selecting session's conduct and the review at selection, not the standard |
| None of these | No | None; no change is warranted |

3. **Whether the stack should change**, answered separately. A poor selection can be right to keep, and a sound one right to change.

**A poor selection** is one where, given the inputs written down at selection time, the choice was sub-optimal. A stack change with requirements, posture, targets, run-cost ceiling, load and the owner's terms all unchanged, and no recorded departure, always opens a review; the selection was poor only when the review finds a cause marked "Yes".

### What a poor selection leaves

Each poor selection writes a backlog item in the home of its lesson, and adds a case to the layer standard's case bank: the inputs as they were and the right answer, written so it reveals nothing about the product. Until the case bank has a home of its own (`backlog:stack-recommendation-bar-after-launch`), the case is kept in that backlog item. A changed layer standard passes its whole case bank in blind runs before release; its measure is the bank's pass rate.
