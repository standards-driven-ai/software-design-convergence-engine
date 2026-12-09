---
backlog_item_uuid: d45c9857-d25a-4ec1-89b4-be82640a583a
backlog_item_slug: feedback-path-home-for-stack-gaps
title: "Give a missing layer or a missing layer standard a home on the feedback path"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "A stack selection next reports a gap on the feedback path"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---

# Give a missing layer or a missing layer standard a home on the feedback path

## What

A home on the feedback path for the two gaps a stack selection must report: a layer with no layer standard, and a need no layer covers. The method sends both to the feedback path, and the feedback path has no row for either. Category: gap.

## Why It Matters

- **The known gap meanwhile:** the selection "reports the gap on the feedback path", but the path is defined for implementation sessions' undecided choices, and its table of homes (this design or a type definition; an implementation standard; a missing or ambiguous criterion; a platform fact learned by running; a new type) names no home for "a layer standard is missing" or "`registry:stack-layers` lacks a layer". A report with no home is de-duplicated with nothing and ruled by no one, so the same gap is found again at every selection.
- **The evidence:** every run in the test raised these gaps and could not place them. One run on a regulated API listed thirteen "no layer standard decides" gaps and eight needs outside every layer; another listed ten needs outside every layer. Both noted that the cited section, `guideline:technical-design` § Who decides, holds the path only in a bullet about implementation sessions, and that the report's form requires its home to be one of the table's rows. In practice the gaps were recorded nowhere durable; this item and its siblings exist because a session wrote them up by hand.

## Context to Resume

- **Where the rules live:** the method's references are `guideline:stack-selection` § The Layered Evaluation, rules 1 and 5 on `main`, and {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} steps 1 and 5 after pull request #2 (branch `records/guidelines-to-patterns`) merges. The path and its table are `guideline:technical-design` § Who decides, "The feedback path" bullet and the table below it; on the pull request's branch an entry takes the form of a pattern for an undecided-choice report, which requires its home to be a row of that table.
- **Proposed rows,** each with who rules:
  - *A layer has no layer standard:* this engine, by the layer's standard and its Decision; the report adds to `backlog:layer-defaults-for-the-first-products`, or to the layer's own item where one exists (as `backlog:operational-data-layer-standard` for `operational-data`).
  - *A need no layer covers:* this engine, by a change to `registry:stack-layers` under a Decision; the report adds to `backlog:needs-no-stack-layer-covers` until that item is resolved, then to a new item.
- **Also settle:** whether a selecting session (not only an implementation session) writes the report, and whether the path's bullet should say so; and whether a selection's reports are de-duplicated against the backlog before anyone rules, as implementation reports are.
- **Open:** whether these homes belong in the feedback path's table or in `guideline:stack-selection` itself, with the table pointing to it.

## Intended Shape

- **Defined target:** the feedback path in `guideline:technical-design` § Who decides names selecting sessions as reporters and has rows for a missing layer standard and a missing layer, each naming the backlog item a report joins; the method's references to the path cite the bullet, not the section heading alone.
- **Done when** a selecting session can file each of its gaps under a named home without inventing one.
- **Trigger that reopens it:** the next stack selection that reports a gap.
