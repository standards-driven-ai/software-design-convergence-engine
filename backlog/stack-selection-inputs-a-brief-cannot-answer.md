---
backlog_item_uuid: 1c34eab1-f162-4921-a2f0-0837c2bb2951
backlog_item_slug: stack-selection-inputs-a-brief-cannot-answer
title: "Make the stack-selection inputs answerable for a product that so far has only a brief"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "The next product is onboarded from a brief, before any of its use cases is taken in"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
  - {record_kind: guideline, record_uuid: 57d55eb8-6170-4b45-94ae-a8dd24bfde3d, record_title: "Design's Boundaries and Intake"}
  - {record_kind: pattern, record_uuid: 66b80629-032f-404e-80da-17bff2dc737c, record_title: "The Parts of a Technical Design"}
---

# Make the stack-selection inputs answerable for a product that so far has only a brief

## What

The inputs, as worded, cannot be answered for a new product that has only a brief: the requirements input asks for use cases that do not exist yet; compliance rules are taken as stated prose that no step turns into a test; the group's standing choices are valid only as workspace Decisions a member cannot produce by answering; and several closed forms are too narrow for ordinary answers. Category: gap.

## Why It Matters

**The known gap meanwhile:** for every new product the session either assumes what is missing, which the method forbids ("a missing input is put to the member, never assumed"), or cannot start. In the test, every run continued only by marking its assumptions, and several layer choices rested on them.

1. **Use cases before any exist.** The requirements input is "the use cases taken in (`guideline:boundaries-and-intake`)", while onboarding settles the stack "before any of its use cases is designed". Whether use cases are taken in before the stack and only designed after is not said. All four invented briefs had prose only. In the regulated API, whether any query is free-text (which decides the `search` layer), the file sizes and formats, and whether email or payments are in scope were unknown; both runs chose "none" for search on an assumption.
2. **Compliance rules no step can test.** "Stated rules" go into the evaluation as prose. *Where readers split:* "the provider's staff must not be able to read client data without the client's key" was read as one key per client firm held by that firm, or as one key held by the group, and "provider" as the cloud host or the group running the service; each reading gives a different key design, cost and availability risk. Whether "logs stay in the EU" covers a provider's control-plane metadata or the CI system's logs; whether the data protection rule for a small web app requires EU storage at all (the reviewer found it does not as written).
3. **Standing choices without Decisions.** The valid answer is "each choice, by the workspace Decision that records it". A member's spoken "none recorded" or "low tolerance" is not in that form, the question is to be asked again, and answering again cannot create a Decision. Shared services, existing data and the source-code host went unanswered in the regulated brief.
4. **Closed forms too narrow, and answers incomplete:**
   - The traffic pattern allows one of three values, and "steady, with a nightly batch peak" (common for business-to-business and regulated systems) fits none.
   - Targets are asked "at each stated load", and the regulated brief gave them only at the growth load; the recovery targets did not say whether they cover a zone or a region.
5. **Recording before the design exists.** Inputs asked at selection are recorded in the design's parts 16 and 17, but for a new product the design's first version is written by onboarding, after selection; the order ask, record, evaluate, write is implied and not stated.

## Context to Resume

- **Where the rules live:** on `main`, `guideline:stack-selection` § Inputs and § Onboarding a Product; `guideline:boundaries-and-intake` for taking in use cases; `pattern:technical-design-parts` § Shape, parts 16, 17 and 19. Pull request #2 (branch `records/guidelines-to-patterns`), not merged when this item was written, moves the questions into {record_kind: pattern, record_uuid: 73e51141-03d6-4781-bca7-ee64adfa3d88, record_title: "The Questions for a Stack Selection's Inputs"} § Shape (its table and follow-ups) and onboarding into {record_kind: pattern, record_uuid: 4cabb3f6-1b64-43b1-b187-c9cd11d2a07d, record_title: "Onboarding a Product's Stack"} § Shape.
- **The traffic pattern's values are Software Product's,** in {record_kind: pattern, record_uuid: 42681833-05a0-4507-99ea-d7a99125e044, record_title: "A Product's Targets File"} § Shape, `traffic_pattern`, in the Software Product engine; widening them is a change in that repository, to which this item points. The mismatch between design's wording and those values is `backlog:stack-selection-vocabulary-and-citation-drift`.
- **Proposed fixes:**
  - *Requirements at selection:* the product's needs as numbered statements read from the brief and confirmed by the member (what the product must do, who uses it, the queries it must answer, data it holds), recorded where intake keeps them; the use cases are designed later from them. `guideline:boundaries-and-intake` says whether this is a light first pass of intake or a separate record.
  - *Compliance as conditions:* each rule restated as testable conditions (which data, where it may be held and processed, including backups, logs and metadata; who may read it and with what key; how long it is kept; what must be erasable), each confirmed by the member before the filters run, and recorded with the design's security part (part 19).
  - *Standing choices:* a spoken answer is accepted and recorded as "asked at selection, no workspace Decision yet", and the session drafts the workspace Decision for the group to ratify; the selection proceeds on the answer and the stack review opens if the Decision, once ratified, differs.
  - *Forms:* the traffic pattern takes a primary value plus named scheduled peaks; recovery targets state their failure scope; a target missing at a stated load is asked, or stated by the member as "same as the growth target".
  - *Order:* onboarding states that answers are held in the selection's working record and written into parts 16 and 17 when the design's first version is written.
- **Open:** whether a brief's numbered needs belong to this engine or to whichever records a product's intake.

## Intended Shape

- **Defined target:** the requirements, compliance and standing-choices rows of the inputs ({record_kind: pattern, record_uuid: 73e51141-03d6-4781-bca7-ee64adfa3d88, record_title: "The Questions for a Stack Selection's Inputs"}, or `guideline:stack-selection` § Inputs on `main`) accept the answers a brief-only product can give, each with its follow-up; onboarding ({record_kind: pattern, record_uuid: 4cabb3f6-1b64-43b1-b187-c9cd11d2a07d, record_title: "Onboarding a Product's Stack"}, or `guideline:stack-selection` § Onboarding a Product on `main`) states the order; a Software Product change widens the traffic pattern. A Decision records it, since `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` § Decision rules that inputs are never assumed and that standing choices are workspace Decisions.
- **Done when** a session onboarding a product from a brief can complete every input without an assumption that the method forbids.
- **Trigger that reopens it:** the next product onboarded from a brief.
