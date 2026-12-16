---
backlog_item_uuid: 8baa4e50-aef2-4226-ac6d-9f68ff39547a
backlog_item_slug: stack-selection-vocabulary-and-citation-drift
title: "Correct the stack-selection records' vocabulary and citation drift"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [debt]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "The stack-selection steps move into patterns on the default branch, or any of these records is next changed"
concerns: [vocabulary, sourcing]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
  - {record_kind: backlog_item, record_uuid: 79defd3c-9cd7-49fa-aea7-24b6682b540f, record_title: "Write the operational-data layer standard"}
---

# Correct the stack-selection records' vocabulary and citation drift

## What

Small corrections across the stack-selection records, all of one kind (a word or a citation that no longer matches what it names): the posture written "experiment" where the value is `experimental`; the traffic pattern written "idle" where the value is `mostly-idle`; examples whose Rule cites no rule; a clause that reads as if standing choices were a layer; two citations in `backlog:operational-data-layer-standard` that break when the stack-selection steps move into patterns; and that item's prices, which cannot be verified as written. Category: debt.

## Why It Matters

**The known gap meanwhile:** a session copying an example writes a value no registry holds, and a session following a citation lands on a section that, once the steps move into patterns, no longer says what is cited. Both blind runs in the test reported each of these.

## Context to Resume

When this item was written, the stack-selection steps were moving out of `guideline:stack-selection` into patterns. Below, "before the move" means the guideline read at `a90e05c`; the patterns are as they reached the default branch at `d35b66f`.

1. **"experiment" for `experimental`.** The value in {record_kind: registry, record_uuid: 7486671a-5f2c-460a-aea1-740cb7003ea1, record_title: "Product Postures"} (in the Software Product engine) is `experimental`. In the patterns: {record_kind: pattern, record_uuid: 73e51141-03d6-4781-bca7-ee64adfa3d88, record_title: "The Questions for a Stack Selection's Inputs"} § Example, "posture (experiment)"; {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} § Example, "posture: experiment" and "experiment posture"; {record_kind: pattern, record_uuid: 18ea774a-9b43-44bc-978f-0e3b10e855b6, record_title: "A Stack Recommendation"} § Example, "experiment posture prefers scale-to-zero compute"; {record_kind: pattern, record_uuid: 74e57807-22d1-47b9-a442-2a8cf24949a4, record_title: "Running a Stack Review"} § Example, "experiment posture". Before the move, `guideline:stack-selection` § Inputs, the Targets row, says "for an experiment, its success measure", where {record_kind: pattern, record_uuid: 42681833-05a0-4507-99ea-d7a99125e044, record_title: "A Product's Targets File"} § Shape says "Under a posture that tests an idea, such as `experimental`". Fix: the value in backticks where a value is meant; "a posture that tests an idea" where the prose means the kind.
2. **"idle" for `mostly-idle`.** `guideline:stack-selection` § Inputs (the Load row, before the move) and {record_kind: pattern, record_uuid: 73e51141-03d6-4781-bca7-ee64adfa3d88, record_title: "The Questions for a Stack Selection's Inputs"} § Shape (the Load row) offer "idle, spiky or steady"; {record_kind: pattern, record_uuid: 42681833-05a0-4507-99ea-d7a99125e044, record_title: "A Product's Targets File"} § Shape, `traffic_pattern`, has `mostly-idle`, `spiky`, `steady`, and uses `idle` for a different thing, the load slug for the cost with no use in `run_cost_ceiling`. Fix: use the targets file's values in backticks and cite the field. (Widening the values for a scheduled batch peak is `backlog:stack-selection-inputs-a-brief-cannot-answer`.)
3. **Rules that cite no rule.** {record_kind: pattern, record_uuid: 18ea774a-9b43-44bc-978f-0e3b10e855b6, record_title: "A Stack Recommendation"} § Shape says the Rule is a layer standard's rule by citation, or "chosen by the session"; its § Example gives "no interface in the use cases", "no files in the use cases" and similar for the "none" lines, which read as rules but cite none. Both runs copied the form and then relabelled it "chosen by the session". Fix: the example's "none" lines cite the layer standard's rule for "none", or read "chosen by the session: no interface in the use cases".
4. **Standing choices placed as if a layer.** `guideline:stack-selection` § The Layered Evaluation, rule 2 before the move ("Layers are taken in the registry's order, the group's standing choices first") and {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} step 1 read as if standing choices were taken before the first layer. Meant: within each layer, a standing choice is applied first, beginning at `provider`. Fix the wording.
5. **Citations in `backlog:operational-data-layer-standard` that break when the steps move into patterns.** § Why It Matters cites "`guideline:stack-selection` § The Layered Evaluation, rule 5", and § Context to Resume cites "`guideline:stack-selection` § Three Tests Across Layers, the pairing test". Both resolved before the move. After it, the guideline's § The Layered Evaluation has no rule 5 and § Three Tests Across Layers is gone; the steps are {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} steps 5 and 6.3. The move does not update the item. Fix: repoint both, in whichever change merges second.
6. **Prices in `backlog:operational-data-layer-standard` that cannot be verified as written.** Its § Context to Resume gives "a small relational instance about 14 US dollars a month; a single search instance about 27; a serverless relational cluster up to about 50", each `TODO(verify)`. They name no provider page, region, instance class or date, so no reading can confirm or refute them. Fix: restate each with the provider, region, instance class or plan, and read it at the provider's pricing page with the date, or remove it. The same § holds two claims that are now verified and can lose their `TODO(verify)`:
   - "The typical time to resume might be approximately 15 seconds"; and the same page adds "If an Aurora serverless instance remains paused more than 24 hours ... the resume time can be 30 seconds or longer".
   - The feature "helps to manage costs for systems that don't have a stringent service level objective (SLO)".
   Both from *Scaling to Zero ACUs with automatic pause and resume for Aurora serverless*, Amazon Aurora User Guide, Amazon Web Services, https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html, read 2026-12-09.

## Intended Shape

- **Defined target:** every posture and traffic-pattern value in the stack-selection guideline and patterns matches its registry or the targets file and is written in backticks; every example's Rule cites a rule or says "chosen by the session"; `backlog:operational-data-layer-standard` cites the steps where they live and holds only figures read at a named page with a date. No Decision is needed: these are corrections, not changes of ruling.
- **Records to change:** `guideline:stack-selection` § Inputs and § The Layered Evaluation; {record_kind: pattern, record_uuid: 73e51141-03d6-4781-bca7-ee64adfa3d88, record_title: "The Questions for a Stack Selection's Inputs"}, {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"}, {record_kind: pattern, record_uuid: 18ea774a-9b43-44bc-978f-0e3b10e855b6, record_title: "A Stack Recommendation"} and {record_kind: pattern, record_uuid: 74e57807-22d1-47b9-a442-2a8cf24949a4, record_title: "Running a Stack Review"}, their § Example and § Shape as listed; `backlog:operational-data-layer-standard` § Why It Matters and § Context to Resume.
- **Trigger that reopens it:** the stack-selection steps' move into patterns reaching the default branch, or the next change to any of these records, whichever is first.
